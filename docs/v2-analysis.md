# FindMeAFlat v2 — Analysis, Research and Architecture Proposal

Status: analysis only, no v2 code yet. Researched 2026-12-06.
Target stack: Elixir, Phoenix, PostgreSQL, Lightpanda, Telegram Bot API, hosted on Fly.io for under $5/month.

Claims are marked **[verified]** when I checked them against a primary source or a live request on the research date, and **[unverified]** otherwise.

---

## 1. Summary

1. The concept (poll saved searches, diff against known IDs, push new listings to Telegram) is sound and maps very well onto Elixir/OTP. A multi-tenant rewrite is a small application: roughly ten tables, three job queues, one webhook.
2. The biggest hurdle is not the stack, it is the portals. Of the six sources in the current app, one no longer exists (Immonet), two sit behind commercial bot protection (ImmoScout24: AWS WAF challenge, Immowelt: DataDome), and the three that still answer plain HTTP have all changed their markup, so the current selectors match nothing.
3. Lightpanda is a good fit for JavaScript-rendered pages without hard bot protection, at a fraction of Chrome's memory. It does **not** get past DataDome or AWS WAF, and neither does anything else coming from a Fly.io datacenter IP. Its role in v2 is narrower than "the scraper".
4. Under $5 on Fly.io is achievable: one `shared-cpu-1x` machine with 512 MB in Amsterdam running Phoenix, PostgreSQL and on-demand Lightpanda costs about $4.00/month list price. Fly's docs currently also state a $5 monthly allowance for personal organizations, which would allow the managed Postgres Developer plan as well.
5. The main efficiency lever is to separate *what is crawled* from *who is interested*: identical search URLs are crawled once and fanned out to all subscribed tenants.
6. Telegram can carry the whole product: onboarding by deep link, login and configuration through a Mini App, per-listing action buttons, groups and topics for households. No passwords and no e-mail provider are needed.
7. Rent assessment ("is this rent too high?") is feasible in layers: a nationwide Mietpreisbremse flag and price-per-m² comparison are cheap; a Mietspiegel-based estimate has to be built city by city, because no central machine-readable Mietspiegel exists, and it can only ever be a range with stated assumptions (section 7).

---

## 2. The current application

### 2.1 What it does

A single Node.js process (`index.js`) loads every module in `lib/sources`, and every *n* minutes runs all of them in parallel. Each source is a declarative description (container selector, field selectors, pagination selector, `normalize`, `filter`) executed by `FlatFinder` (`lib/flatfinder.js`) through `x-ray`. New IDs are compared against a JSON file (`lowdb`, `lib/store.js`), formatted as Markdown and sent to one Telegram chat (`lib/notify.js`).

The good ideas worth keeping:

- Sources as declarative data plus two small functions.
- The user builds the search on the portal and pastes the URL; the portal does the heavy filtering.
- Post-filters the portals lack (blacklist words, wanted districts, max radius).
- Periodic full pagination crawl, otherwise first page only.

### 2.2 Why it cannot be multi-user

- Configuration is read with `require('conf/config.json')` at module load in nine places, so config is process-global and immutable until restart.
- One Telegram token and one `chatId` are baked into `lib/notify.js`.
- The store is keyed by source name only, so "already seen" is global, not per user.
- Sources are singletons instantiated at `require` time.

### 2.3 Defects that the rewrite should not inherit

| Where | Problem |
|---|---|
| `lib/flatfinder.js:51` | A listing is stored as known even when sending failed. Combined with `parse_mode: 'Markdown'` (`lib/notify.js:29`) and unescaped titles and addresses, any listing whose text contains `_`, `[` or `` ` `` is rejected by Telegram with HTTP 400 and silently lost. |
| `lib/flatfinder.js:112` | The address is put into the Google Maps URL without URL encoding. |
| `lib/flatfinder.js:87` | `_crawlCount` starts at -1; the "every 10th run" full crawl fires on runs 1, 11, 21, … only by accident of the post-increment, and the counter is lost on restart. |
| `lib/utils.js:3` | The blacklist regex is built from raw user input (no escaping) and relies on `\b`, which is not Unicode-aware in JavaScript, so terms starting or ending with an umlaut never match as whole words. |
| `lib/utils.js:10` | `maxDistanceInKilometres` is a string in the config and is compared with an integer. |
| `lib/store.js:19` | Every new ID rewrites the whole JSON file; the list grows forever. |
| Sources | `normalize` functions call `.split`, `.replace` on fields that may be missing; one malformed card throws and fails the whole source for that cycle. |
| First run | With an empty store, every listing on the result pages is "new" and is sent. |
| Runtime | `Dockerfile` uses `node:14-alpine` (end of life), `tg-yarl`, `request-x-ray` and `lowdb@1` are unmaintained. |

### 2.4 State of the sources today **[verified]**

One plain HTTPS GET per portal with a desktop Chrome user agent, from a datacenter IP, on 2026-12-06:

| Source | Result | Meaning for v2 |
|---|---|---|
| ImmoScout24 | HTTP 401, page "Ich bin kein Roboter", loads `…edge.sdk.awswaf.com/…/challenge.js` | AWS WAF JavaScript challenge. Not scrapeable by plain HTTP. |
| Immowelt | HTTP 403, body loads `ct.captcha-delivery.com/c.js` | DataDome. Not scrapeable by plain HTTP. |
| Immonet | Redirects to `immowelt.de/#x-sunset-redirect=imn` | Portal was merged into Immowelt. Drop the source. |
| Kleinanzeigen | HTTP 200, 27 ads in static HTML; classes `ad-listitem` and `aditem-main--middle--price` no longer exist | Reachable by plain HTTP; selectors must be rewritten. |
| WG-Gesucht | HTTP 200, 28 offers in static HTML; `detail-size-price-wrapper` gone, cards are now `.wgg-list-card.offer_list_item` | Reachable by plain HTTP; selectors must be rewritten. A reCAPTCHA script is referenced, so blocking under load is likely. |
| Immosuchmaschine | HTTP 200, 10 results in static HTML; `data-expose-id` gone, `data-id` present | Reachable by plain HTTP; small selector fix. |

So the repository as it stands delivers nothing today. A rewrite does not lose working functionality.

---

## 3. Research

### 3.1 Lightpanda

Facts **[verified]** from the project README:

- Headless browser written in Zig with V8; not a Chromium fork. AGPL-3.0. Only nightly builds, no tagged releases.
- Linux x86_64 and aarch64 binaries (glibc ≥ 2.35 / 2.38, so Debian-based images work and Alpine does not), Docker image `lightpanda/browser`.
- Two usage modes that matter here:
  - One-shot: `lightpanda fetch --dump html|markdown --wait-until … --wait-selector … --wait-ms … --obey-robots <url>`.
  - Server: `lightpanda serve --host --port 9222` speaking CDP (and WebDriver BiDi), usable from Puppeteer/Playwright or any CDP client.
- Implements DOM, XHR/Fetch, cookies, custom headers, proxy support, network interception. Telemetry is on by default (`LIGHTPANDA_DISABLE_TELEMETRY=true`).
- Vendor benchmark: 123 MB peak for 100 pages versus 2 GB for headless Chrome.

Reported by third parties **[unverified]**:

- Idle footprint of the CDP server around 17–27 MB.
- CDP coverage is partial (Page, Network, Runtime, DOM are solid); one browser context per CDP connection.
- Detection: a 2026 fingerprint test found CDP automation flags exposed, no fonts or plugins and implausible viewport geometry; Cloudflare Turnstile and FingerprintJS detect it. Reviews recommend real Chrome for protected sites.

Elixir integration:

- `light_cdp` 0.2.1 on Hex is a CDP client written for Lightpanda (navigate, evaluate, DOM queries, process management). It has about 400 downloads in total and one GitHub star **[verified]**; treat it as code to read or vendor, not as a dependency to rely on.
- General CDP clients exist (`cdp_ex`, `chrome_remote_interface`) but target Chrome.

**Not done:** I could not run the Lightpanda binary in the research sandbox. Which target pages it renders correctly, and its real memory peak on them, is the first thing to measure.

### 3.2 Portals and comparable projects

- **Flathunter** (Python): states that ImmoScout24 "can not be crawled by Flathunter without using Capmonster" and that paid captcha solving does not guarantee passing; Kleinanzeigen is handled with headless Chrome. **[verified, README]**
- **Fredy** (Node.js, multi-user, SQLite, source-available with Commons Clause): the closest existing product to what v2 would be. Its model is Provider → Job (providers + channels + blacklist) → Channel (configured notification adapter). It uses a reverse-engineered ImmoScout24 **mobile API** (`api.mobile.immobilienscout24.de`, `POST /search/list`, page size up to 100, sort `-firstactivation`) and translates pasted web URLs into API parameters. It documents that Immowelt "answers any plain request with the DataDome wall", that on a VPS anti-bot systems block "based on IP reputation alone", and recommends a German residential or mobile proxy; "Plain VPNs and datacenter proxies do not help here." It de-duplicates across portals by living space, room count and location. **[verified, project docs]**
- I did not call the ImmoScout24 mobile API myself. Whether it currently works anonymously is **[unverified]**; using it is outside ImmoScout24's terms.

### 3.3 Telegram Bot API

Current version is Bot API 10.5 (2026-11-22) **[verified, changelog]**. Relevant capabilities:

| Capability | Use in v2 |
|---|---|
| Webhooks with `secret_token` header | One HTTPS endpoint in Phoenix; no polling process. |
| Deep links `t.me/<bot>?start=<payload>` and `?startgroup=` | Onboarding and invitations without asking anyone for a chat ID. |
| Mini Apps (signed `initData`) and Login Widget | Authentication and the configuration UI; a LiveView inside Telegram. |
| Inline keyboards and `callback_query` | Per-listing actions: shortlist, hide, mute source, "contacted". |
| `editMessageText` / `editMessageReplyMarkup` | Update a sent listing when its price changes or it goes offline. |
| `sendPhoto` / `sendMediaGroup`, link preview options, `sendVenue` | Listing image and map pin instead of a bare link. |
| Forum topics in groups; topics in private chats (9.3, 9.4) | One topic per search, for a household group or a single user. |
| `my_chat_member` updates | Detect that a user blocked the bot or removed it from a group and pause their searches. |
| `message_reaction` updates | Optional lightweight feedback (👍/👎) without buttons. |
| `setMyCommands` with scopes and languages, menu button | German/English command lists, Mini App entry point. |
| Ephemeral messages (10.2, 10.3) | In groups, confirm an action only to the person who tapped. |
| Rich messages with tables (10.1–10.3) | Possible digest or comparison view; new, so library support may lag. |

Limits **[verified, Bots FAQ]**: about 1 message per second per chat, 20 messages per minute per group, about 30 messages per second overall; exceeding them returns 429 with `retry_after`.

Elixir libraries: `ex_gram` 0.72.0 was updated on 2026-11-23, one day after Bot API 10.5, and ships a Plug for webhooks and a Req adapter **[verified, Hex]**. `telegex` is generated from the API spec as well. A hand-written client over `Req` is also realistic, since v2 needs about a dozen methods.

### 3.4 Phoenix, Ecto, Oban

- Phoenix 1.8 (docs at v1.8.17) has **scopes**: a struct carrying the current user/organization that generators thread through every context function and query, with `schema_key`, `route_prefix` and test helpers configurable per scope. This is the framework's own answer to foreign-key multi-tenancy. **[verified, Phoenix guide]**
- Ecto documents two tenancy approaches: foreign keys (optionally enforced through `prepare_query/3`) and one PostgreSQL schema per tenant via query prefixes. Prefixes need migrations per tenant and are unnecessary at this scale.
- Oban (open-source edition) provides PostgreSQL-backed queues, unique jobs, retries with backoff, cron and pruning. Global rate limiting is an Oban Pro feature; per-host politeness has to be implemented in the app.
- HTML parsing: `Floki` or `LazyHTML`; HTTP: `Req`.

### 3.5 Fly.io pricing

All **[verified]** against fly.io/pricing and docs.fly.io on the research date; prices in USD per month, excluding tax.

| Item | Price |
|---|---|
| `shared-cpu-1x` 256 MB | $2.19 (iad), $2.28 (ams), $2.53 (fra) |
| `shared-cpu-1x` 512 MB | $3.69 (iad), $3.84 (ams), $4.26 (fra) |
| Additional RAM | $6.00 per GB (raised from $5 on 2026-10-01) |
| Volume | $0.15 per GB provisioned |
| Volume snapshots | first 10 GB free |
| Stopped or suspended machine | $0.15 per GB rootfs, no CPU/RAM charge |
| Shared IPv4, IPv6, first 10 certificates | free |
| Dedicated IPv4 / static egress IP | $2.00 / about $3.60 |
| Egress Europe | $0.02 per GB |
| Managed Postgres "Developer" | $4.00: two shared-1x 256 MB nodes with failover, storage included up to 5 GB, 20 connections, daily backup, no PgBouncer, pauses after 15 minutes without a client connection |
| Managed Postgres "Basic" | $38.00 plus storage |

Fly's pricing docs state: "Your personal organization can use the Free plan, with $5 of usage every month" once a card is added. A third-party article from October 2026 says new organizations have no free allowance. The two contradict each other; check the billing page of the actual account before relying on the allowance.

Autostart of a stopped machine happens only for requests through Fly Proxy; there is no documented scheduler fine enough for a five-minute crawl. A crawler therefore needs an always-on machine (or an external pinger, which adds a dependency for little gain).

Community reports on running Phoenix + LiveView + Oban in 256 MB are mixed: some run comfortably around 170 MB, others see out-of-memory kills. **[unverified]**

---

## 4. Hurdles

1. **Bot protection on the two largest portals.** ImmoScout24 and Immowelt cannot be read with HTTP or, according to the available reports, with Lightpanda, and Fly egress addresses are datacenter IPs. The realistic options, none of them free of cost or risk:
   - ImmoScout24 through the reverse-engineered mobile API (cheap, plain HTTP, against the terms, may break).
   - A German residential proxy plus a real Chrome for protected portals (exceeds both the memory and the money budget; could be an opt-in "bring your own proxy" per tenant later).
   - Ingesting the portals' own e-mail alerts through an inbound mail address (compliant, but adds latency and an inbound mail service).
   - Launching without them.
2. **Selector rot.** Every reachable portal changed its markup since the last fix here. v2 needs recorded HTML fixtures per source, parser tests, and runtime health checks ("target returned zero cards three times in a row" → admin alert in Telegram). Embedded structured data (JSON-LD, hydration JSON) should be preferred over CSS classes where present.
3. **Legal exposure grows with tenancy.** A private tool is one thing; a service that scrapes on behalf of other people is another (portal terms of use, database rights under §87b UrhG, unfair-competition claims). Telegram user and chat IDs are personal data under GDPR, and listings can contain private landlords' names. Mitigations: invitation-only, low request rates, store only the fields needed, deep-link to the portal instead of republishing content, delete data for tenants who leave. This is not legal advice.
4. **Memory budget.** BEAM, PostgreSQL and a browser in 512 MB works only if the browser is not resident and runs one page at a time.
5. **Lightpanda maturity.** Nightly-only releases, incomplete Web APIs, telemetry on by default, AGPL. Running the unmodified binary as a separate OS process does not affect the licence of the Phoenix app; shipping a modified Lightpanda would trigger AGPL obligations for that binary.
6. **Telegram specifics.** Per-chat and per-group rate limits, 429 handling, message formatting (the current app loses listings to Markdown errors), users who block the bot, group privacy mode, and an API that had seven releases in 2026.
7. **Operating PostgreSQL yourself** on a single volume: no failover, backups are your job.
8. **Fairness between tenants.** One tenant with twenty searches must not consume the request budget for a portal. Needs per-tenant quotas and a global per-host budget.
9. **Latency versus politeness.** Flat hunting rewards being first within minutes. Polling each target every 3–5 minutes during the day is the practical floor without drawing blocks.

---

## 5. Opportunities

1. **Shared crawling.** Listings are public and identical for everyone; two tenants searching the same city produce the same or overlapping crawl targets. Crawl once, match many. An additional tenant in an already-covered city costs almost nothing.
2. **Zero-credential product.** Telegram identity replaces registration, password reset and e-mail delivery, which also removes a paid dependency.
3. **Listings become stateful.** Because each delivery is a row with a Telegram `message_id`, v2 can offer a shortlist, "contacted / viewing / rejected" states, notes, price-drop edits and "no longer available" marks. In a household group, both people see the same state.
4. **One topic per search.** A group with forum topics (or topics in the private chat) separates "2 rooms Wedding" from "3 rooms Pankow" without multiple bots.
5. **Uniform post-filters and enrichment** across portals: price per m², cross-portal duplicate detection, quiet hours, digest mode.
6. **Sources the big projects ignore.** Municipal housing companies and small regional portals typically have no bot protection and often render with JavaScript — exactly the case Lightpanda is good at.
7. **Live operations view.** A LiveView dashboard of source health, last crawl, error rates and queue depth is nearly free with Phoenix and Oban.
8. **BEAM fit.** Thousands of timers, per-chat rate limiters and supervised external processes are ordinary OTP building blocks; no Redis, no separate worker fleet.

---

## 6. Proposed architecture

### 6.1 Principles

- One Phoenix release, one PostgreSQL database, no other services.
- Tenants own *searches* and *deliveries*. *Crawl targets* and *listings* are global and tenant-agnostic.
- Use the cheapest fetch tier that works for a source; a browser is the exception.
- Every external effect (HTTP fetch, Telegram send) is an Oban job; state transitions are database rows with unique constraints, so restarts and retries cannot duplicate or lose notifications.

### 6.2 Data model

```
workspaces            tenant; a person or a household
users                 telegram_user_id, name, locale
memberships           workspace_id, user_id, role
chats                 workspace_id, telegram_chat_id, type, title, status (active/blocked)
invites               code, created_by, used_by           (admission control)

searches              workspace_id, name, chat_id, message_thread_id,
                      filters (min/max price, size, rooms, districts, blacklist),
                      quiet_hours, paused
search_targets        search_id, crawl_target_id

crawl_targets         source, canonical_url (unique per source), params,
                      interval, next_crawl_at, last_ok_at, consecutive_failures,
                      baseline_done
listings              source, external_id (unique per source), url, title,
                      price_cents, size_sqm, rooms, address, zip, district,
                      image_url, fingerprint, first_seen_at, last_seen_at, raw
target_listings       crawl_target_id, listing_id         (which target saw it)

deliveries            search_id, listing_id (unique together), status
                      (pending/sent/failed/suppressed), telegram_message_id,
                      user_state (new/shortlisted/hidden/contacted), sent_at
```

Tenancy is by foreign key: `workspace_id` on `chats`, `searches` and (through `search_id`) `deliveries`, exposed to the code as a Phoenix 1.8 scope, so every context function takes the scope as its first argument. PostgreSQL row-level security can be added later as a second line of defence; it is not needed to start.

A workspace is deliberately close to "a Telegram chat": whoever is a member of the household group is a member of the workspace. Access control then mirrors something users already manage.

### 6.3 Pipeline

```
Oban cron (every minute)
  └─ Dispatcher: crawl_targets due and subscribed by ≥1 active search
        └─ CrawlJob (unique per target)                    queue :crawl / :browser
              fetch (tier 1–3) → parse → normalise → upsert listings
              └─ for each listing new to this target:
                    match against subscribed searches (filters in Elixir)
                    insert delivery (ON CONFLICT DO NOTHING) + NotifyJob,
                    in one transaction
                          └─ NotifyJob                       queue :notify
                                per-chat rate limit → sendPhoto/sendMessage
                                → store message_id, status = sent
                                429 → snooze retry_after; 403 → chat blocked, pause

Telegram webhook → verify secret → dedupe update_id → handle
  /start <payload>, callback_query (buttons), my_chat_member, web_app data
```

Details that matter:

- **Baseline.** The first crawl of a new target stores what it finds and sends nothing (optionally the three newest as a preview). A search added to an existing target starts from "now".
- **Adaptive interval.** 3–5 minutes during the day, 15–30 at night, exponential back-off after 403/429, a circuit breaker per source, jitter on every schedule. Targets with no active subscriber are not crawled.
- **Politeness.** One in-flight request per host, a global request budget per host per minute shared by all tenants (a small GenServer token bucket), honest `Accept-Language`, conditional requests where a portal supports them.
- **Formatting.** Send text with explicit `entities` or HTML parse mode built by an escaping function; never interpolate portal text into Markdown.
- **Cross-portal duplicates.** `fingerprint` = zip + rounded size + rooms + price. A second sighting becomes "also on …" on the existing message instead of a new notification.
- **Retention.** Prune listings not seen for 60 days and completed Oban jobs daily; the database stays far below 1 GB.

### 6.4 Sources and fetch tiers

A source is a module implementing a behaviour:

```elixir
@callback canonicalize(url :: String.t()) :: {:ok, target_params} | {:error, reason}
@callback fetch_plan(target) :: {:http, Req.Request.t()} | {:browser, url, opts}
@callback parse(body :: binary) :: {:ok, [raw_listing]} | {:error, reason}
@callback normalize(raw_listing) :: {:ok, Listing.attrs()} | :skip
```

| Tier | Mechanism | Cost | Sources |
|---|---|---|---|
| 1 | `Req` + HTML/JSON parser | ~0 MB extra, milliseconds of CPU | Kleinanzeigen, WG-Gesucht, Immosuchmaschine (all verified reachable), JSON endpoints |
| 2 | `lightpanda fetch --dump html --wait-selector …` as a supervised one-shot OS process, concurrency 1, hard timeout | Tens of MB for a few seconds, nothing when idle | JavaScript-rendered pages without bot protection (housing companies, small portals) |
| 3 | Real Chrome through a residential proxy | Out of budget | ImmoScout24 web, Immowelt — not planned |

Running Lightpanda one-shot rather than as a resident CDP server keeps idle memory at zero, isolates crashes, and needs no CDP client library. CDP mode is only needed if a source requires interaction (clicking, multi-step sessions); then a minimal client over a WebSocket library, informed by `light_cdp`, is enough.

In the Docker image the binary is copied from the official image at a pinned digest (`COPY --from=lightpanda/browser@sha256:… `) onto the Debian-based runtime image Phoenix generates anyway, with `LIGHTPANDA_DISABLE_TELEMETRY=true`.

### 6.5 Telegram integration

- One bot for all tenants. `POST /telegram/webhook` checks `X-Telegram-Bot-Api-Secret-Token`, acknowledges immediately and processes asynchronously.
- **Onboarding:** an invite link `t.me/<bot>?start=<invite>` creates user, workspace and private chat in one tap. `?startgroup=<token>` attaches a household group to a workspace.
- **Configuration:** a Mini App opened from the bot's menu button; Phoenix validates `initData` (HMAC with the bot token), builds the scope and serves LiveViews: searches, filters, destinations, shortlist. A pasted portal URL is validated and canonicalised by the source module on the spot.
- **Commands** for the essentials without opening the UI: `/searches`, `/pause`, `/resume`, `/add <url>`, `/help`.
- **Listing message:** photo, title, price, size, rooms, price per m², district, portal link, map link, and buttons `⭐ Shortlist`, `🚫 Hide`, `✉️ Contacted`.
- **Admin chat:** source health alerts and a daily summary go to the operator's own chat.

### 6.6 Application structure

```
lib/findmeaflat/
  accounts/      users, workspaces, memberships, invites, scope
  searches/      searches, filters, matching
  crawling/      crawl_targets, dispatcher, crawl job, host rate limiter
  sources/       behaviour + one module per portal, fixtures in test/
  fetch/         http (Req), browser (Lightpanda port wrapper)
  listings/      listings, fingerprinting, retention
  notifications/ deliveries, notify job, message rendering
  telegram/      API client, webhook handler, init-data verification
lib/findmeaflat_web/
  controllers/telegram_webhook_controller.ex
  live/          searches, shortlist, admin health
```

### 6.7 Hosting on Fly.io

| Option | Composition (ams) | List price | Assessment |
|---|---|---|---|
| **A** | One `shared-cpu-1x` 512 MB machine running the release and PostgreSQL, 1 GB volume | $3.84 + $0.15 ≈ **$4.00** | Fits the budget without relying on any allowance. PostgreSQL is self-operated: tune it small (`shared_buffers` ≈ 24 MB, `max_connections` ≈ 20), take daily volume snapshots (free up to 10 GB) and a periodic `pg_dump`. |
| B | App machine 256 MB + PostgreSQL machine 256 MB + 1 GB volume | $2.28 + $2.28 + $0.15 ≈ $4.71 | Cleaner separation, but 256 MB for BEAM plus a browser process is too tight. |
| C | App machine 256/512 MB + Managed Postgres Developer | $6.28 / $7.84 | Best operations (failover, backups). Over budget at list price; $1.28 / $2.84 if the $5 personal-organization allowance applies. |

Rough memory plan for option A: BEAM 100–150 MB, PostgreSQL 50–80 MB, Lightpanda 0 MB idle and up to ~120 MB while one page renders, system 40 MB, plus 256 MB swap as a safety margin (`swap_size_mb` in `fly.toml`). `auto_stop_machines` stays off because the crawler is the workload.

Recommendation: build for option A and keep `DATABASE_URL` as the only coupling, so moving to option C is a configuration change once the allowance question is settled for the account.

---

## 7. Rent assessment: using knowledge of the German rental market

Requirement added after the first draft: the service should know the German rental market (Mietspiegel and related sources) and advise whether the rent in a listing is too high.

### 7.1 What "too high" can be measured against

| Layer | Reference | Coverage | Availability |
|---|---|---|---|
| Legal status | Is the municipality subject to the Mietpreisbremse (§§ 556d ff. BGB)? Then the rent at the start of a tenancy may exceed the local comparative rent (ortsübliche Vergleichsmiete) by at most 10 %, subject to exceptions. | 752 municipalities in 14 federal states, 30.9 million inhabitants (BBSR, January 2026); the instrument runs until 2029-12-31. **[verified]** | BBSR publishes the municipality list as an XLSX file. One import, refreshed a few times a year. |
| Local comparative rent | The city's Mietspiegel: a table or regression model giving a rent range by size, year of construction, location quality and fittings. | Cities above 50,000 inhabitants are obliged to have one since the 2022 reform. **[verified]** | No central or machine-readable source. Each city publishes its own PDF or web calculator with its own structure, renewed about every two years. For Berlin, the location quality (Wohnlage: einfach/mittel/gut) per address is open data (WFS, licence dl-de/zero-2.0); the rent table itself is a PDF. **[verified]** |
| Existing rents | Census 2022: average net cold rent per m², down to grid cells, reference date 2022-05-15, open data with attribution. | Nationwide | Download from the Census atlas. Describes existing tenancies, not new lettings, and is ageing. **[partly verified: dataset exists; grid file for rents not inspected]** |
| Asking rents | The service's own data: median €/m² per postcode or district and size band over the last 90 days. | Wherever the service crawls | Free by-product of the shared crawl; improves with every tenant and city. |

Two further legal markers can be shown for orientation: rents more than 20 % above the comparative rent (§ 5 WiStG) and roughly 50 % above (§ 291 StGB, as applied by courts). I state these from general knowledge of the law and did not re-check them in this research.

### 7.2 Hurdles specific to this feature

1. **Mietspiegel are a per-city data project.** Every city needs its own model (table lookup or regression formula, its own feature list, its own location classification) and an update every two years. Realistic scope: start with one city, add others on demand.
2. **Copyright.** OLG Stuttgart (14.07.2010, 4 U 24/10) held that a qualified Mietspiegel can be protected by copyright and is not an official work under § 5 UrhG; some cities state that theirs may only be used for personal purposes. Computing with the figures is a different act from republishing the document, but the terms of each city's Mietspiegel need to be read before its values are built in. Berlin's Wohnlage data is explicitly open.
3. **Listings lack the inputs.** A Mietspiegel needs net cold rent, living space, year of construction, exact address and fittings. Result cards give price, size, rooms and district; the year of construction and fittings are on the detail page or in free text, the exact address is often withheld, and cold versus warm rent is not always labelled. Consequences: a second request per listing (only for listings that match a search), text extraction, and an output that is a range with a confidence level, not a single figure.
4. **Exceptions are invisible in a listing.** The cap does not apply to dwellings first used and let after 2014-10-01 or after comprehensive modernisation, and a higher previous rent may be carried over; furnished and short-term lets follow their own rules. The service can only say "above the cap unless an exception applies" and name the exceptions that look plausible (for example: year of construction 2019 detected, "möbliert" detected).
5. **Legal advice.** Individual legal advice is restricted by the Rechtsdienstleistungsgesetz. A non-binding calculator is on the safe side: the Federal Court of Justice accepted the rent calculator of wenigermiete.de, which gives the comparative rent "rein rechnerisch und unverbindlich" (BGH, 27.11.2019, VIII ZR 285/18). Wording should therefore be "orientation", state its assumptions, and point to a tenants' association for a binding assessment.
6. **The law is moving.** A reform package (index rents, furnishing surcharges, short-term lets) was at draft stage in 2026 and an expert commission is due to report by the end of 2026. Thresholds, exceptions and validity periods must be versioned data, not constants in code.
7. **Cost of language-model use** (see 7.4).

### 7.3 Design

Principle: every number comes from deterministic code and stored reference data; a language model is used only to read listing text and to phrase the explanation.

Additional tables:

```
municipalities        ags, name, state, mietpreisbremse (bool), ordinance_valid_until
rent_references       kind (mietspiegel/census/asking), geography, segment,
                      low, mid, high, valid_from, valid_to, source
listing_features      listing_id, cold_rent_cents, warm_rent_cents, built_year,
                      furnished, index_or_graduated_rent, temporary, address_precision,
                      wohnlage, method (parsed/llm), confidence
assessments           listing_id, reference_id, comparative_low/mid/high, cap,
                      delta_percent, verdict, confidence, assumptions, explanation
```

One module per city implements a behaviour, with the city's figures kept in a versioned data file:

```elixir
@callback applies?(municipality, date) :: boolean
@callback required_features() :: [atom]
@callback estimate(features) ::
            {:ok, %{low: Money.t(), mid: Money.t(), high: Money.t(), assumed: [atom]}}
            | {:insufficient, missing :: [atom]}
```

Pipeline extension, run only for listings that matched at least one search:

```
NotifyJob (unchanged, immediate)
EnrichJob   detail page fetch → parse → feature extraction → listing_features
AssessJob   pick best available reference (Mietspiegel > asking stats > census)
            → assessment → editMessageText adds one line to the sent message
```

Sending first and adding the assessment by message edit keeps the time-to-notification unchanged.

What the user sees:

- One line on every listing, for example: `14.20 €/m² · district median 12.80 · Mietspiegel 8.90–11.40 · about 25 % above the cap (if no exception applies) · confidence: medium`.
- A `Why?` button that returns the calculation: inputs used, inputs assumed, reference and its date, plausible exceptions, and the disclaimer.
- A per-search setting: mark, mute or still deliver listings above a chosen threshold.
- `/check <link or pasted text>` to assess any listing, including ones found elsewhere.
- For Berlin, the Wohnlage is looked up per address through the city's WFS on demand and cached, so no bulk address import is needed. Where only the street or district is known, the estimate widens to cover the possible location classes.

### 7.4 Language model

Useful for two bounded tasks: extracting structured features from free listing text (year of construction, furnished, index or graduated rent, temporary let, flat swap, required housing entitlement certificate), and turning a computed assessment into a readable German explanation. A conversational "adviser" grounded in curated notes on tenancy law is possible later; it raises the legal-advice question in 7.2 more sharply than a calculator does.

There is no official Anthropic SDK for Elixir, so the Messages API would be called over HTTP with `Req`, using structured outputs for the extraction.

Order-of-magnitude cost, assuming 1,500 matched listings per month at about 1,500 input and 300 output tokens each, at list prices as of 2026-11 (output including thinking will be somewhat higher):

| Model | Price per million tokens (in / out) | Per listing | Per month |
|---|---|---|---|
| Claude Haiku 5.5 | $0.10 / $0.50 | ≈ $0.0003 | ≈ $0.45 |
| Claude Opus 5.5 | $4.00 / $20.00 | ≈ $0.012 | ≈ $18 |

This is outside the Fly.io bill but inside the spirit of the $5 target. Parsing labelled fields first and calling a model only for what remains reduces the volume further.

### 7.5 Stages

1. Nationwide and cheap: price per m², own asking-rent median, Mietpreisbremse flag from the BBSR list.
2. First city Mietspiegel model (Berlin suggests itself: open Wohnlage data, and the current example configuration targets Berlin), with detail-page enrichment and the `Why?` explanation.
3. Text extraction and explanations by language model.
4. Further cities, each after reading that city's terms of use.

---

## 8. Suggested order of work

1. **Spikes before any product code** (each answers one open question):
   - Run Lightpanda against three candidate tier-2 pages; record success and peak memory.
   - Boot a bare Phoenix + Oban release next to PostgreSQL on a 512 MB Fly machine; record resident memory after 24 hours.
   - Decide the ImmoScout24 question (section 9).
2. **Core:** schema and scopes, source behaviour with the three tier-1 sources and fixtures, crawl pipeline, webhook, `/start` onboarding, notifications with buttons.
3. **Product:** Mini App configuration UI, groups and topics, source-health alerts, admin dashboard.
4. **Market knowledge:** the stages in section 7.5.
5. **Extensions:** Lightpanda tier with first sources, cross-portal duplicates, listing lifecycle edits, quiet hours and digests.

## 9. Decisions needed

| Decision | Options | My recommendation |
|---|---|---|
| ImmoScout24 | Mobile API (against terms, may break) · e-mail alert ingestion · leave out | Leave out of the first version; build the source behaviour so it can be added. Decide with the legal risk in mind, since it is your name on the service. |
| Who may use it | Invitation-only · open registration | Invitation-only. It bounds load, portal attention and legal exposure. |
| Where the code lives | New repository · new branch here | New repository; nothing of the Node.js code carries over except the ideas, and this repository is a fork with MIT history. |
| Telegram client | `ex_gram` · own thin client on `Req` | `ex_gram` for the API calls and its webhook Plug, own dispatch logic. |
| First city for the Mietspiegel model | Berlin · another city | Berlin, unless you or your sister are searching elsewhere. |
| Language model for extraction and explanations | None (parsing only) · Claude Haiku 5.5 · Claude Opus 5.5 | Your call, as it trades quality against a budget you set; the table in 7.4 shows what each costs. |

---

## Sources

- Lightpanda: https://github.com/lightpanda-io/browser · https://scrapeops.io/web-scraping-tools/lightpanda/ · https://computingforgeeks.com/install-lightpanda-headless-browser-linux/ · https://hex.pm/packages/light_cdp · https://github.com/lessless/light_cdp
- Portals and comparable projects: https://github.com/flathunters/flathunter · https://github.com/orangecoding/fredy · https://github.com/orangecoding/fredy/blob/master/reverse-engineered-immoscout.md · https://github.com/orangecoding/fredy/blob/master/doc/providers.md · https://www.versicherungsbote.de/id/4948858/Immonet-Abschaltung-eroeffnet-Maklern-neue-SEO-Spielraeume/
- Telegram: https://core.telegram.org/bots/api-changelog · https://core.telegram.org/bots/api · https://core.telegram.org/bots/faq · https://hex.pm/packages/ex_gram
- Phoenix and Ecto: https://phoenix.hexdocs.pm/scopes.html · https://hexdocs.pm/ecto/multi-tenancy-with-foreign-keys.html · https://hexdocs.pm/ecto/multi-tenancy-with-query-prefixes.html
- Rental market: https://www.bbsr.bund.de/BBSR/DE/forschung/fachbeitraege/wohnen-immobilien/mieten-preise/mietpreisbremse/01-start.html · https://www.bundesregierung.de/breg-de/aktuelles/verlaengerung-mietpreisbremse-2350648 · https://gdi.berlin.de/geonetwork/srv/api/records/eddbff85-7d58-37a3-9578-d68425654e24 · https://www.berlin.de/sen/wohnen/_assets/service/mietspiegel2024.pdf · https://zensus2022.de/EN/Census_results/02-release-of-results.html · https://haufe.de/recht/deutsches-anwalt-office-premium/urheberrechtsschutz-fuer-mietspiegel_idesk_PI17574_HI2645032.html · https://www.lto.de/recht/juristen/b/bgh-viii-zr-285-18-legal-tech-wenigermiete-de-inkassodienstleistung-weite-auslegung-abtretung-wirksam-rechtsdienstleistungsgesetz · https://www.bundesregierung.de/breg-de/aktuelles/reform-des-mietspiegels-1829154 · https://www.m3-saar.de/mietpreisbremse/
- Fly.io: https://fly.io/pricing/ · https://docs.fly.io/about/pricing · https://fly.io/mpg/ · https://docs.fly.io/launch/autostop-autostart · https://dev.to/pavel-hostim/flyio-pricing-2026-what-changed-on-1-october-and-what-it-costs-in-europe-1pjl · https://community.fly.io/t/oom-on-small-elixir-phoenix-application/25850
