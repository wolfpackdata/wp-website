# Public Rates Page — Design & Content Spec v1

**Responds to:** [public-rates-design-brief.md](public-rates-design-brief.md) (Ry's strategy brief — authoritative where they'd conflict)
**Companion doc:** [public-rates-consistency-contract.md](public-rates-consistency-contract.md) (what mirrors the Q3 page vs. what intentionally differs)
**Status:** Planning approved rulings baked in · no code written yet
**Target:** `rates/` in this repo → canonical public URL `https://intake.wolfstrategyllc.com/rates_public/` (deployed copy in `ai-coaching-intake`, R12 — the only live copy since GitHub Pages was turned off for this repo on 2026-07-30, #74)

---

## 1. Thesis

The direct-link Q3 page closes a deal already in motion. This page's only job is to make
a **30-minute conversation feel like the obvious, safe next step** — and it does that by
being the rates page with nothing to hide. Transparency is the hook; the call is the ask.
The sale happens on the call, not on the page.

Success metric (from the brief): **fewer, better calls.** A good-fit visitor books feeling
informed; a bad-fit visitor self-selects out before taking a calendar slot.

## 2. Rulings ledger (all decided — do not re-litigate at build time)

| # | Ruling | Decision |
|---|--------|----------|
| R1 | Phone number | **Dropped.** Contact = email + LinkedIn + calendar CTA only. |
| R2 | Coupon bridge | **Compressed.** 25% shareable coaching coupon stated as a Focus/Solo perk; the $50-invoice-credit mechanics stay on the Q3 page. |
| R3 | Public home | **github.io path**, Wix links to it (Ry repoints Wix himself). **Superseded by R12 (2026-07-28)** — the public home is now the intake URL. |
| R4 | Folder / URL | **`rates/`** (renamed from `rate-page-public/`). Evergreen — no quarter in the URL. |
| R5 | Project tier depth | **Monthly prices shown.** Each tier: name, monthly $, hrs/wk, contract length, effective $/hr, save %. **Dropped:** kickoff-retainer amounts and the bar-chart rate ladder. |
| R6 | Coaching depth | **Exact pack prices**, all four packs — low-ticket transparency models the posture. |
| R7 | Proof content | **Compact credibility only.** About-Ryan block + hero credential stats. No application-screenshot grid — proof lives on the upcoming "Business Applications built" page; link it from here once it exists. |
| R8 | Terms depth | **Condensed trust terms.** Keep: no added fees/taxes, ACH −2%, 2-yr rate grandfathering, 90-day change notice, no-contract hourly, 30-day project out, billing-questions email. Drop: Net 7 (ruled out in draft-1 feedback, 2026-07-23), retainer-due-in-full, coupon math, coaching billing mechanics. |
| R9 | Funnel | **One CTA: contact us** (`https://www.wolfstrategyllc.com/contact-3`, same tab, since 2026-12-21, #317 — it replaced the 30-minute-call calendar `zHNd1NA9wzb4VRLw5`, #32; the visitor requests the call through the contact form). Three instances: nav, hero, closing. **No intake-form links anywhere** — coaching is book-first; the intake is sent after booking (matches the approved `ai-coaching/` page, deliberately diverges from the Q3 page's two intake links). |
| R10 | Dating | **Evergreen.** No version stamp in headline/URL/framing. Quiet *"rates last reviewed: \<Month YYYY\>"* line instead (hero kicker + footer). |
| R11 | ROI-calculator cross-link (added 2026-07-28) | The coaching section mirrors the Q3 page's **second, navy-ghost button** linking the AI ROI Calculator at its canonical public URL `https://intake.wolfstrategyllc.com/roi-calculator/` (source in this repo's `roi-calculator/`) — see the contract's mirror-set entry (`wp-rates-page#39`/#40). A consideration-stage **tool link, not a funnel fork**: the calendar CTA stays first and primary, and R9's book-first / no-intake-links rule is untouched. The Q3 page's skeptic-nudge line above the row does **not** port (contract D13; Ry, 2026-07-28). |
| R12 | Public home → intake subdomain (added 2026-07-28) | **Canonical public URL is `https://intake.wolfstrategyllc.com/rates_public/`** — a deployed copy in `ai-coaching-intake/rates_public/` (`ai-coaching-intake#34` / #59 here), same copy-on-change policy as the ROI calculator: this repo stays the source of truth, never edit the deployed copy, re-copy on change. The page's canonical/`og:url`/`og:image` tags point at the intake URL; the github.io path still serves. Supersedes R3. |
| R13 | Path cards are navigation (added 2026-07-28) | The two §3.3 path cards **jump to their sections**: the **heading and the image** of each card link to `#engagements` (AI Engineering & Applications) and `#coaching` (AI Coaching for Professionals) — Ry, 2026-07-28 (#62). **Relative fragments, never absolute intake URLs** — the page serves from two origins (intake `…/rates_public/` and github.io `…/rates/`), and an absolute href would send a github.io reader cross-origin instead of scrolling; the fragment resolves to `https://intake.wolfstrategyllc.com/rates_public/#coaching` at the canonical home. The image link is `aria-hidden` + `tabindex="-1"` so the heading link is the card's single tab stop and single announced link. Rest-state cue is a muted `↓` (`↗` stays reserved for off-site links); hover coral is the existing allowed "link hover" use, so the coral ration is unchanged. Public-page-only — contract D14. |
| R14 | Portfolio cross-link (added 2026-08-05) | A closing `#work` section below `#contact` with a single **navy-ghost** button, *"See recent projects"*, linking the portfolio at its canonical public URL `https://intake.wolfstrategyllc.com/portfolio/` (source in this repo's `portfolio/`) — Ry, 2026-08-05 (#127). **This closes D9**, which dropped the Q3 page's application-screenshot grid on the note that *"proof lives on the upcoming Applications page"* — that page now exists, so this is the link to it rather than a grid rebuilt here. A consideration-stage **link, not a funnel fork**, exactly as R11: the calendar CTA stays primary and R9's book-first / no-intake-links rule is untouched. **Ghost, never coral** — the ration in `rates/css/rates.css` is fully spent and a coral button here would compete with the booking CTA directly above it. **Absolute URL is correct here** (unlike R13's fragments): the portfolio is a different page, not a section of this one. Public-page-only — the Q3 page has no counterpart — contract D15. |
| R15 | Pilot project section (added 2026-08-18 as a band; **restructured 2026-09-06**) | A full-width **`<section id="pilot">` placed immediately BEFORE `#engagements`** — the **first pricing a reader meets** — offering the **$500-kickoff pilot** with a single **navy-ghost** button, *"See the pilot project"*, linking `https://intake.wolfstrategyllc.com/pilot-project/` (source in this repo's `pilot-project/`). **Unlike R11/R13/R14 this is a MIRROR-SET item, not a delta**: the pilot landed on the Q3 page first by Ry's sequencing ruling (`wp-rates-page#42`/PR `#43`, merged 2026-08-18) and this page derives from it; the 2026-09-06 restructure went Q3-first again (`wp-rates-page#50` → #283 here). **The six facts must match the Q3 page exactly:** $500 kickoff · covers the first 6 hours · $85/hour after that, billed once at the end · 30 calendar days · 10–20 hrs/week is the recommendation · ≈ $2,900 billed at the end in the 10-hrs/week example. **List no inclusions** (no named systems, no deliverable inventory), **state no total pilot price** (≈ $2,900 is the only figure of that shape and it is explicitly an example), and **name no post-pilot rate and no fence** — day 31 is negotiated on the call. **Ghost, never coral** (unchanged — the CTA stays navy; note the sheet's ration itself grew by one on 2026-09-08, see R19), and no `target="_blank"` (same-property link, as R11/R14). `/pilot-project/` is `noindex`; linking it from this indexed page does not make it indexable, so the reason it is unlisted is untouched. ⬅️ **PLACEMENT REVERSED, 2026-09-06.** The original ruling put the band *after* the curve, on the reasoning that ahead of the tiers it "would anchor every reader at the cheapest number on the page." Ry reversed it deliberately, knowing that. His reason, verbatim: *"I realize this is a big change that offers a big discount, that is why I'm making it and putting it up top."* ⚠️ **The no-hours rule is RETIRED, not weakened** — see the retirement note under §3.11a. It is not a live rule and must not be restated as one, or re-derived from the arithmetic. |
| R16 | Pilot nav item (added 2026-09-06) | **`Pilot project` is the FIRST item in the sticky nav**, ahead of Engagements, mirroring the Q3 nav (`wp-rates-page#50`) — contract §1. R15's original ruling said *"no new nav item"*; that fell with the placement reversal, because a section that is the page's opening pricing and is *not* in the nav reads as an ad above the content rather than as part of it. **Relative fragment `#pilot`, never an absolute intake URL** — R13's reasoning applies unchanged: the page serves from two origins, and an absolute href would send a github.io reader cross-origin instead of scrolling. Nav items stay **not coral**; the coral nav CTA is still the *"Book an intro"* button, and the ration is unchanged. |
| R17 | Hourly rail moves below the tiers (added 2026-09-06) | The hourly rail is now the `#engagements` **floor, not its entry**: section order is **tier cards → `.tiers__caption` → rail**, and the rail's column label reads **BASE RATE W/O CONTRACT**. Mirrors the Q3 page (`wp-rates-page#48`/`#50`) — contract §1. The reason is compositional, not commercial: with the pilot taking the page's opening-price slot (R15), a reader meets the pilot, then the tiers, then the base rate **everything above it is discounted from** — which is what the rail actually is, and what its old entry-point label no longer said. R5 is untouched: the rail still shows no kickoff-retainer amounts (contract D5). |
| R18 | Q3 portfolio + case-study buttons (added 2026-09-06) | **A Q3-page ruling, recorded here** because this spec is where the two pages' relationship lives — the contract carries it as delta D16. Upstream, the dead portfolio placeholder became a **live navy-ghost button** to `https://intake.wolfstrategyllc.com/portfolio/`, and two application tiles gained a navy-ghost `btn--sm` *"Read the case study"* link placed **after** `.app__blurb`. **Ghost, not coral — and the Q3 coral ration dropped 9 → 8** as a result, enumerated in that page's `css/rates.css` header comment. ⚠️ **This ruling's closing sentence was corrected on 2026-09-08 (#299).** It read: *"Coral counts only ever go down, on both pages; a ration that moves back up is a regression, not a ruling."* The first half is the **default** and still governs a session's own judgment — but the second half was too strong and R19 is the counter-example: a ration **may** move up when **Ry asks for a named placement**, dated in the sheet and in `docs/site-brief.md` §2. What has not changed is that a session may never add a coral use on its own initiative. This correction is about who may authorize an increase, not about loosening the ration. **Nothing ports here**: D9 bans the application-screenshot grid on this page, so there is no grid for these buttons to sit in — this page reaches the portfolio through its own closing `#work` section (R14/D15), unchanged. |
| R19 | Pilot section rendered as three blocks (added 2026-09-08) | The `#pilot` section renders its six points as **three `.pblock` cards** in a `.pblocks` grid — **Kickoff & rate** ($500 / KICKOFF FEE, points 1–3) · **Recommended pace** (10–20 / HOURS PER WEEK, points 4–5) · **After the 30 days** (point 6) — echoing the `.tier` cards below rather than the `.rail` panel it replaced. **NO COPY CHANGED**: all six points are verbatim, and block 3's heading is point 6's own bold lead-in promoted out of the list with the remainder of that sentence as its body. The only strings added are the three mono kickers and block 2's sub-label. `.pblock__head` carries a `min-height` so the divider rule lands at the same height in all three cards — **re-measure it if the figure size, kicker or sub-label changes.** The CTA stays **section-level, below the grid**, and stays navy-ghost (R15). ⚠️ **PUBLIC-PAGE-ONLY — contract D17.** The Q3 page keeps the single panel; this is the first layout divergence between the pair, it is deliberate, and the six facts still mirror exactly. **Coral:** the kickoff card takes the border + raised surface `.tier--featured` uses — Ry authorized this one placement, and it is the **first increase on this sheet's ration** (7 → 8 by the brief's count, 8 → 9 by the sheet's own enumeration; ruling X-3's original discrepancy is carried forward, not resolved). See `docs/site-brief.md` §2 and the corrected note in R18. |

## 3. Page architecture (in order)

Every section must stand alone reasonably well — the brief assumes the page gets linked,
screenshotted, and read out of context.

### 3.1 Sticky nav
Same pattern as the Q3 page. Brand → `https://www.wolfstrategyllc.com`. Links:
**Pilot project · Engagements · How it works · AI Coaching** (no Portfolio — R7; the
"Terms" link dropped and "Coaching" renamed "AI Coaching" on 2026-07-28, mirroring the Q3
nav — see the contract's nav entry). **`Pilot project` is first**, linking the `#pilot`
fragment — added 2026-09-06, R16. Coral CTA: **Book an intro**.

### 3.2 Hero
- Kicker (mono `.k` voice): `Rates & engagement guide · last reviewed <Month YYYY>`
- H1 (Ry's approved draft-1 wording, 2026-07-23):
  > **Know the rate before the call.**
- Lede (Ry's follow-up wording, 2026-07-23): *"Pricing shouldn't require a discovery
  process. Review everything here, then let's have an exploratory call to see if the fit
  is real."* One coral CTA (the calendar). Optional ghost CTA → `#coaching`.
- Credential stats strip ports from the Q3 hero (20 yrs data & code · 10 yrs COO · 3+ yrs
  building with AI · outcomes over activity · …) — this is most of the page's proof budget (R7).

### 3.3 Context before numbers (new section — brief directive)
Short framing block **ahead of the first price**. Tight — framing, not a hero-heavy landing
page. Contents:
- Who this is for: teams that need analytics/automation/AI systems built (projects), and
  working professionals who want AI in their actual workflow (coaching).
- What an engagement looks like: reserved weekly time, a collaborative SOW, visible work.
- **Standard-engagements note (verbatim intent):** the rates below are standard
  engagements; **larger or unusual scopes are custom-quoted.** (Preserves negotiating room
  without undermining the transparency posture.)
- **The two path cards are the section's navigation** (R13): each card's heading and image
  scroll to that path's own section — left → `#engagements`, right → `#coaching`. A reader
  who self-selects here doesn't hunt for the matching prices.

### 3.4 Projects — standard engagements (`#engagements`)
Section lede carries the rate-curve rationale (voice: where a number has a rationale, show
the rationale): *one curve — the more time you block off, the less each hour costs; the
discount is already built into every tier.*

**Order within the section, since 2026-09-06 (R17): tier cards → caption → hourly rail.**
The pilot section (§3.11a / R15) sits above this whole section and is the page's first price.

- **Three tier cards** (per R5, each card):
  - Project · Base — $10,800/mo · 20 hrs/wk · 1 month · effective $125/hr · save 10%
  - Project · Focus — $12,400/mo · 25 hrs/wk · 2 months · effective $115/hr · save 15% — **featured** (coral border + "Most popular" badge, as on Q3)
  - Project · Solo — $13,500/mo · 30+ hrs/wk · 3 months · effective $105/hr · save 20% — "Best rate" badge
  - Tier one-liner feet keep the Q3 spirit (proving ground / sweet spot / full throttle).
  - Save percentages are **Ry's round numbers** — mirrored as printed, never recomputed.
- **Hourly rail, LAST** — column label **BASE RATE W/O CONTRACT** — $135/hr · no contract ·
  4-hour minimum · under 10 hrs/wk · billed on delivery. Perks: 2 bonus hours per 15 booked;
  upgrade to any tier anytime, pro-rated. (The Q3 page's *"kick off for $500 — the retainer
  covers your first 4 hours"* line is retainer mechanics — it stays there, R5 / contract D5,
  and it is a **different $500** from the pilot's kickoff, which covers 6.)
- **No** kickoff-retainer rows (R5). The **ladder bar chart is gone from both pages** as of
  2026-09-06 — it was deleted upstream, so it is no longer a delta to hold (contract D5).
- Close with the custom-quote reminder if it didn't land in 3.3.

### 3.5 The call (`#process`) — the conversion engine
Promoted and reframed from the Q3 process section. Two beats:
1. **What the 30 minutes is:** unbilled; you describe the problem, I listen; you leave
   knowing exactly what working together would look like. Then: proposal & SOW iterated
   together transparently → price/deliverables/timeline finalized together ("there's
   always a conversation to be had") → time gets blocked and work begins. (Soften the Q3
   "retainer comes in" step — retainer mechanics are off this page.)
2. **What it isn't:** no pitch deck, no pressure — the prices were already on the page.
   *(This line is the whole strategy in one sentence — keep it.)*
Coral CTA repeat.

### 3.6 The Wolfpack Advantage
Port the check-list from the Q3 page (custom web applications, agentic dev environment,
isolated client data + DPA, reusable AI skills, live ROI dashboards, evidence over
consultant theater, collaborative SOW, radical Notion visibility, weekly working sessions).
The `wolfpack-advantages.png` collage may port with it (already public on the Q3 URL).
Trim only if the page runs long — the list is proof, and proof budget is thin here (R7).

### 3.7 AI Coaching (`#coaching`)
- Same positioning lede as Q3 (45-min 1:1 video sessions, no contract, no prerequisites).
- **All four packs, exact prices** (R6): Single $99 · 3-Pack $269 (≈$90/session, save
  10%) · 6-Pack $499 (≈$83/session, save 15%) · **10-Pack** $799 (≈$80/session, save 20%).
  Every 6th session free; packs never expire; nonrefundable. (Repriced 2026-09-06; the
  fourth card was the "9 + 1 bonus" pack until then.)
- **Compressed coupon perk** (R2), one line inside this section (no standalone bridge):
  *Focus and Solo project clients get a shareable 25%-off coaching coupon (terms apply).*
- **CTA = the contact page** (R9, since #317). No intake link, no "skip the call" note.
- Closing block (R11, mirrors Q3 minus its nudge line — D13): two-button row —
  coral-ghost calendar CTA first, navy-ghost *"Calculate what AI is worth to you"* →
  `https://intake.wolfstrategyllc.com/roi-calculator/` second.

### 3.8 About Ryan (compact — R7)
Photo + name + roles line + a trimmed bio (~2 short paragraphs max: the operator-with-an-
engineering-skillset arc, the $300K→$30M and $20k-MRR receipts, Cornell OR&IE). LinkedIn
link. No superlatives — the numbers are the adjectives.

### 3.9 Billing & terms, condensed (`#terms`)
"The fine print, in plain sight" framing survives — on a public page it's the proof of the
hero's claim. Single condensed group (R8): no added fees or taxes · ACH takes 2%
off · rates grandfathered 2 years for active clients · ≥90 days' notice before any rate
change · hourly has no contract · ending a project takes 30 days' notice · questions
welcome → `fin@wolfstrategyllc.com`.

### 3.10 Contact / final CTA
"Bring us the problem" framing from Q3. Coral CTA (calendar) + `main@wolfstrategyllc.com`
+ LinkedIn. **No phone (R1), no intake note (R9).**

### 3.11 Portfolio cross-link (`#work`) — R14
Closing section, **below** `#contact`. Kicker *"Before you decide"* · title *"See what the
work looks like"* · one-line lede tying rates to the work they buy · a single **navy-ghost**
button *"See recent projects"* → `https://intake.wolfstrategyllc.com/portfolio/`.

Sits last at Ry's instruction (2026-08-05), so the final section is a consideration-stage
offramp rather than the booking ask. **No coral** (ration spent — see R14), and no second
destination beyond the portfolio.

### 3.11a Pilot project section (`#pilot`, above `#engagements`) — R15
A full-width `<section id="pilot">` sitting **immediately before the projects section**, so it
is the **first pricing on the page**. Kicker *"Pilot project · 30-day engagement"* · title
*"What does a pilot project look like?"* · lede *"A pilot is a 30-day working engagement. You
pay $500 to start, and nothing else until the 30 days are up."* · a **$500 / KICKOFF FEE**
figure slot · six points · one **navy-ghost** button *"See the pilot project"* →
`https://intake.wolfstrategyllc.com/pilot-project/`.

**Since 2026-09-08 (#299) those six points are laid out as THREE CARDS, not one panel** —
`.pblocks` holding three `.pblock` articles, grouped **1–3 / 4–5 / 6**, each with a mono kicker
and a figure or lead: **Kickoff & rate** ($500 / KICKOFF FEE) · **Recommended pace** (10–20 /
HOURS PER WEEK) · **After the 30 days** (*"Day 31 is an open door."*). The kickoff card is
coral-bordered; the button sits **below the grid**, still section-level and still navy-ghost.
The points themselves are **unchanged and verbatim** — see R19, and contract **D17** for why
the Q3 page deliberately still shows the single panel.

**The number stays 3.11a although the section moved.** It was numbered out of sequence in the
first place so that renumbering would not break inbound references to R14/§3.11, and that
reasoning survives the move: the section now sits ahead of §3.4 in the page, and this heading
keeps its id.

**The six points, in order** — these are mirror-set facts and must match the Q3 page exactly
(contract §1):

1. **$500 to get started** — the kickoff fee covers the first **6 hours**.
2. **$85 / hour after that** — the pilot rate, billed once at the end of the **30 calendar days**.
3. **You set the ceiling** — cap the hours, name a deliverable, or both; past the 6 covered
   hours there is no minimum.
4. **10–20 hours per week is the recommendation** — the range where a real deliverable gets
   built inside the window. A recommendation, never a commitment.
5. **The worked example** — 10 hours per week for 30 days is about **$2,900** billed at the end.
   Kept at "about $2,900" by Ry's ruling on #296 (2026-09-06): the 4-week derivation stands and the
   example stays under $3,000 by pricing strategy; do not recompute it to 30 days.
6. **Day 31 is an open door** — a project tier, continued hourly, or stop.

**Guardrails, all of them rules rather than preferences:** list **no inclusions** (no named
systems, no deliverable inventory — Ry, 2026-09-06); state **no total pilot price**, since
`≈ $2,900` is the only figure of that shape and it is explicitly an example, and the example's
all-in total is never printed anywhere; name **no post-pilot rate and no fence**. **Singular
throughout** — *a pilot*, not *each pilot*: one per client is enforced on the call and stated
nowhere, so nothing here may imply repeatability. **No measured outcome** of any kind.

**The CTA is not coral** — a coral button here would outrank the booking CTA, so it stays
navy-ghost (R15, unchanged by R19). ⚠️ **But this sheet's ration is no longer full**: it went
**up** on 2026-09-08 (#299) for the pilot's **kickoff block**, which Ry authorized for that one
placement — see **R19**, `rates/css/rates.css`'s header comment, and `docs/site-brief.md` §2.
What survives here is a constraint on the **button**, not a claim that the section is coral-free;
a session still may not add a coral use on its own judgment. Mirror-set, not a delta: the Q3 page
carries the same section (`wp-rates-page#50`), it went there first again this round, and the
facts must match — though since #299 the **layout** deliberately differs (contract D17).

⚠️ **THE NO-HOURS RULE IS RETIRED — 2026-09-06, Ry's call. Do not reinstate it, and do not
restate it as a live rule.** Until that date this spec required the band to state **no hours,
no weekly commitment and no effective hourly rate**, and to close on the disarm sentence *"a
pilot buys a scoped outcome rather than reserved time, so it sits off the rate curve above"* —
because $5,000 over two to three weeks divided out beneath the effective rate named a few lines
below it. **The rule and the disarm sentence are dead together**: retired, not weakened, not
softened, and not re-derivable from the new numbers. The $85/hr, the 6 covered hours and the
10–20 hrs/week recommendation now publish deliberately, above a $135/hr base rate, and Ry made
the call knowing exactly how the arithmetic reads. His reason, verbatim:

> "I realize this is a big change that offers a big discount, that is why I'm making it and
> putting it up top."

The old fixed-fee facts — the **$5,000 fee**, the **two-to-three-week window** and the **two
included systems** — left the mirror set on the same date and are history, not copy.

### 3.12 Footer
Wordmark · *rates last reviewed \<Month YYYY\>* · link to wolfstrategyllc.com.

## 4. What is banned (the not-salesy contract)

No urgency, scarcity, or countdowns · no "book before rates change" (the 90-day-notice
term makes it dishonest anyway) · no lead-capture forms, email gates, or popups · no
newsletter or contact-form fork (one CTA — brief) · no obfuscated "starting at" pricing ·
no unattributed hype quotes or superlatives · no disabled/placeholder buttons (the Q3
portfolio placeholder does **not** port) · no dark-pattern anything.

## 5. Design system

- Inherits the Q3 page's system (`wp-rates-page/css/rates.css` is the pattern library):
  navy `#000B29` ground, 4px radius cards, Roboto 700 headings / Montserrat body, mono
  `.k` kicker labels, `--surface`/`--line` tokens.
- **Coral `#F95954` discipline** — own CSS file (`rates/css/rates.css`) carries a header
  comment enumerating every allowed use, kept true (same convention as `ai-coaching/`).
  Planned allowance: nav CTA, featured tier (border + badge), the three section CTAs
  (call section, coaching, contact), link hover, focus ring. Nothing else.
- Where coral is a fill, text on it is **navy, never white** (AA).
- 16px minimum body font (iOS zoom), `scroll-behavior: smooth`, sticky nav.

## 6. Head / SEO (indexed — unlike both sibling intake-domain pages)

- `<title>`: `Rates & Engagement Guide — Wolfpack Data & Strategy` (no quarter/version).
- Meta description: transparency posture + the two offerings, ~155 chars.
- **No robots meta** (indexable). Canonical: `https://intake.wolfstrategyllc.com/rates_public/`
  (R12, 2026-07-28 — the anticipated custom-domain move happened via a deployed copy in
  `ai-coaching-intake`; Web Property Map governs; one Pages custom domain per repo).
- OG/Twitter tags: title, description, `og:image` (logo or a purpose-made card — decide at
  build), `og:url` = canonical.
- **No external requests**: fonts + images self-hosted in `rates/` (copy font files and
  needed images from `wp-rates-page`, read-only source at `c:\wp\wp-rates-page`).

## 7. Build & ship checklist (for the implementation session)

1. Build `rates/index.html` + `rates/css/` + `rates/fonts/` + `rates/img/` per this spec.
2. Verify: real browser open; phone width via the **390px-iframe trick** (per CLAUDE.md —
   headless Chrome fakes overflow below ~492px); AA contrast on navy; every link works;
   zero external requests; each section reads sensibly in isolation.
3. Fill in the real "last reviewed" date at ship time (both hero kicker and footer).
4. Update this repo's `CLAUDE.md` (new `rates/` section) and the **Web Property Map**
   (new public URL; also touches the map's open rates-consolidation items) — then tell Ry
   the map was updated, per standing instruction.
5. Ry repoints/creates the Wix link himself (R3) — not ours to do.
6. After Ry approves a good version: author the **handoff prompt for the `wp-rates-page`
   session** (see consistency contract §4) — the two repos are not connected.
