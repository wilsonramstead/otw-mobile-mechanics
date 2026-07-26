# OTW Mobile Auto Mechanics — Demo Site

On-the-way **mobile mechanic** demo for the Wilson's Websites pitch pipeline. Single self-contained
`index.html` (inline CSS + minimal JS, works from `file://` and with JS disabled).

## Business
- **Name:** OTW Mobile Auto Mechanics — mobile mechanic (comes to you, "OTW = On The Way")
- **Base:** Wesley Chapel, FL 33544 — serves Wesley Chapel, Zephyrhills & New Tampa (+ Land O' Lakes, Lutz, surrounding Pasco)
- **Rating:** 4.7★ / 113 Google reviews
- **Phone:** (813) 607-0113 → `tel:+18136070113`, `sms:+18136070113`
- **No existing website.**

## Angle / voice
"OTW = On The Way — the truck that carries the fix." Warm, reassuring, neighbor-not-garage tone.
The parts ride on the work truck, so most repairs land in one driveway visit (brake grommet **and**
a dead battery in one visit when no Zephyrhills garage had time); dead-car mornings diagnosed at
home; no upsell. Deliberately differentiated from the other mobile-mechanic demo
`on-the-move-auto` (New Port Richey, West Pasco) — that one is cold asphalt-black + electric-blue +
lime with a hard garage voice; OTW is warm bone + brick-maroon + marigold and serves the **other**
side of Tampa Bay.

## Design
- **Palette ("Dawn Dispatch"):** warm bone `#F6EFE3` base · espresso ink `#241C17` (dark sections/footer)
  · brick-maroon brand `#8C2B26` · marigold-amber accent `#E79A2B`. Unique vs the site registry.
- **Fonts (assigned):** display **Tomorrow** (400–700), body **Almarai** (300/400/700/800) — both
  Google Fonts, verified HTTP 200, unused elsewhere in the registry.
- Sticky header with click-to-call + text buttons (no fixed bottom call bar). Company/process
  framing, no owner-shrine. Long brand name wraps in the mobile header. Mobile overflow guardrails
  (`overflow-x:clip`, `min-width:0`, longhand vertical padding). IntersectionObserver fade-ins
  respecting `prefers-reduced-motion`. LocalBusiness (`AutoRepair`) JSON-LD with `aggregateRating`.

## Reviews used (real names, from public Google profile)
- **Jim Goeke** 5★ — brake grommet + dead battery, no Zephyrhills garage had time, parts were on the truck (only mention of Ezechiel by name)
- **Fletcher Erwin** 5★ — woke to a dead car, came to his home, running again in no time
- **John Battersby** 5★ — broken-down work-truck rescue, "super honest, great communicator, and a truck with all you need"

## Images (Unsplash — all verified HTTP 200, viewed for fit, globally unique across `websites/*/index.html`)
- `photo-1745513945238-8f058b67f265` — roadside hood-up diagnosis (hero + og:image)
- `photo-1706899963791-519e86a93c1d` — diagnostic probe on engine bay (mobile diagnostics)
- `photo-1760317890314-e964ffd7e6a6` — brake caliper + drilled rotor, wheel off (brakes)
- `photo-1597766370173-a14200ec0b42` — red/black jumper cables (batteries & alternators)
- `photo-1644183230182-85bcf9b0ec5f` — hands in an open engine bay (driveway repairs / why-media)
- `photo-1575397206509-3a7e27e09a0e` — pickup in a residential driveway (why-media tag / work-truck)
- `photo-1703532283343-fb6ddd4ba0ca` — pickup in a driveway, moody (CTA band background)

Stock imagery is labeled in the footer as representative — swap for the client's own truck/job
photos after sale.

## Deploy (when it goes live)
- Target URL: `https://wilsonramstead.github.io/otw-mobile-mechanics/` (matches `og:url`)
- On go-live: remove the `noindex` meta + DEMO comment, swap in real photos, point the domain.

## Domain
- **otwmobilemechanics.com — AVAILABLE (~$11).** README note only; not registered.

## Verification (all passing)
noindex + DEMO comment · E.164 `tel:`/`sms:` (12 links, all `+18136070113`) · absolute og:image ·
og:url → Pages URL · twitter:card summary_large_image · Wilson Innovations footer credit →
wilsoninnovations.net · JSON-LD aggregateRating 4.7 / 113 · no `position:fixed` call bar ·
no forbidden claims (licensed/insured/24-7/hours/emails/founding year) · overflow-x:clip ·
brand wrap `max-width:11em` ≤560px · Ezechiel named once · 7/7 photos globally unique.

---
Website by [Wilson Innovations](https://wilsoninnovations.net).
