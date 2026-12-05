# Tom McDonald — builder showcase

I work in the trades in Columbia, Tennessee, and I build software for the companies around me.

I help run [Lewisburg Plumbing & Heating](https://lpandh.com), my family's plumbing, heating, and electrical company (established 1912). I use Grok, Grok Build, and Grok Bot, together with coding agents, to ship the tools below and to run day-to-day work at the company.

The implementations live in private repositories. This page is the public write-up, with stills and a short film already in the repo. No source code, and no customer data.

---

## WalkQuest

A portrait iPhone auto-battler with collectable painted chibi heroes. You pick a team of three, play a short string of fights, choose boons, and tap ultimates when they charge. A fight is about 30–60 seconds; a run is about 5–10 minutes. Walking in real life is meant to earn the draws that add heroes and gear. The game stays playable without walking.

It is a Unity project, built for iPhone. The current work is a rebuild of an earlier tactical-campaign version. Combat for the first milestone is built and waiting on phone playtesting. The full run loop, step rewards, and draw banners are still ahead.

The look is original painted chibi art — heroes, creatures, backdrops, and gear icons — produced through a repeatable art pipeline. Grok produced animations and video assets and reviewed code, alongside other tools used for stills and engineering.

*Who uses it:* me, during development and phone playtests. It is not released.

![WalkQuest film still — the Necromancer and summoned allies](assets/walkquest-poster.jpg)

[Crypt Command](assets/walkquest-crypt-command.mp4) — a 16-second portrait animation Grok produced for the game (4.5 MB).

![Animation frames from the same Grok film pass](assets/walkquest-animation-frames.jpg)

![Guild Hall screen and related film stills](assets/walkquest-guild-hall.jpg)

---

## Git Stronk (workout tracker)

A native iOS strength-training log I built to keep programs and history under my control, without a bundled coaching or AI chat product.

You organize training as Plan → Folder → Routine. Routines can be built in the app or pasted in as a small Markdown format that a person or a chat agent can write. Workout history imports from a one-row-per-set CSV. During a set you get rest timers, previous-set references, and an Apple Watch companion for completing sets and following the timer. There is a history dashboard, weekly review, and a JSON export you can hand to whatever analysis tool you want.

Apple Health is opt-in. When it is on, each newly finished workout can be saved as a single Traditional Strength Training workout. The app does not read Health data. Data stays on the device unless you export it.

*Who uses it:* me, on iPhone, with a Watch companion. It is in TestFlight (0.1.0). It is not on the public App Store.

![Git Stronk app icon](assets/gitstronk-icon.png)

---

## Git Fed (food tracker)

A native iOS food tracker for one household. It covers everyday calorie and protein logging, including barcode scanning and freely available food data, and a shared kitchen: one person records the batch that was cooked, and each person logs their own portion privately.

I used to track food in Lose It. Git Fed is meant to keep the parts of that workflow that work — quick logging, barcodes, calories and protein, simple trends — and make shared dinners and individual portions easier. It is a companion to Git Stronk, with a separate app identity and no shared database. Household kitchen sharing is opt-in (CloudKit) and still being proven with a real second account.

*Who uses it:* me, with a household TestFlight group. Version 0.3.0 is in TestFlight. It is not on the public App Store.

![Git Fed welcome screen](assets/gitfed-welcome.png)

![Git Fed kitchen, with a labeled sample batch](assets/gitfed-kitchen.png)

---

## Dashboards for local companies

I built an operations dashboard for a local pool-service company. It sits on a stored history and API so the office can review operations, chemistry, alerts, and billing views without repeatedly hitting the vendor system for every look. A synthetic fixture exists for local demonstration.

I also built an internal marketing KPI dashboard for Lewisburg Plumbing & Heating (Looker Studio on the public website's analytics): users and sessions, phone-click and request-service leads, sources, landing pages, and device split.

*Who uses it:* the pool-service operator, and LP&H for its own website metrics.

Existing dashboard screenshots name the client or include real source figures, so they are not in this public folder.

---

## Job scheduler

Lewisburg Plumbing & Heating's HVAC tech app is an offline-first field PWA. Technicians create and update jobs, notes, and photos on a phone or tablet and sync when they have a connection. Office staff review submitted work.

The office daily schedule is the job scheduler: pick a day, see that day's jobs by status (not started, started, completed), and use an optional map with status-colored pins. Jobs can have a scheduled date. Addresses open navigation; phone numbers open the dialer. Field work still functions offline and syncs later.

*Who uses it:* LP&H office staff and HVAC technicians, on the company's deployment path. This is an internal tool, not a public app store product.

---

## Ratebook

On LP&H's internal data platform (a read-only pipeline out of the office accounting system into a source-independent store), I am building a ratebook: a read-only API and office view of item-level summaries from billed invoice lines.

Each summary is grouped by service item and unit. It returns billed amount and rate statistics, quantities, and how often a charge appears. The response is designed not to include customer or invoice identifiers, line descriptions, addresses, or raw source rows. It is a price-evidence view for the business, not a dump of the books. This is still being tested.

*Who uses it:* LP&H, as an internal reference on what the company has actually billed for service items.

The screenshot below is from the office review screen running on invented demo data, not live books.

![LP&H ratebook office review, invented demo data](assets/lph-ratebook.png)

---

## Hollow Foundry

Hollow Foundry is my trades web service. I look at local shops — roofing, plumbing, concrete, lawn, and similar trades near Columbia, Tennessee — whose websites are weak or missing, then offer a simple, mobile-first site: a tap-to-call header, services, towns, hours, reviews, and a clear request path.

Outreach is done as Hollow Foundry, not as a cold AI persona. There is no public sample site in this repo.

*Who uses it:* local trades shops I approach.

---

## Grok Bot fleet, running a real trades company

I run a small fleet of Grok Bots against the actual work of Lewisburg Plumbing & Heating and the projects above, rather than as demos.

- **Brogrok** — chief of staff. Coordinates the other bots and reports only what is worth my time.
- **LP&H inbox bot** — helps work the company inbox.
- **Google Business Profile bot** — helps keep the company's public profile and posts in order.
- **Finance bot** — finance briefings and related follow-up.
- **Nutrition coach bot** — personal nutrition coaching, alongside the food tracker.
- **Bot-designer bot** — helps design further bots.
- **Foundry bot** — a notes-keeper for the Foundry vault, which is how I organize this work.

This is the part I cannot put in a GitHub repo: the bots are in daily use on a 100-year-old family business, with a human still making the calls that should stay human.

---

## How to look at this work

Source repositories are private on purpose (family business data, a client dashboard, personal health and food logs). If you are reviewing this for Grok for Builders and want a walkthrough, I can demo any of the above live.

- Family company: [lpandh.com](https://lpandh.com)
- X: [@tmcdon89](https://x.com/tmcdon89)
