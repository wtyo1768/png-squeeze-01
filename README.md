# png-squeeze-01-run-20261127 — entry v2 (NOT submitted)

Competition: `png-squeeze-01-run-20261127`, $100 total, 50 paid places,
deadline 2026-11-29 05:00 UTC (13:00 Taipei).
Files: `main.ts` (pure Node, no installs, no network, deterministic),
`LICENSE` (MIT, starter's). Repo total 19,138 bytes — well under the 1 MiB cap.

## Method (`main.ts`, v2 = v1 + one change)
- Decode with the kit's own PNG codec logic (adapted from
  `program/scorer/checker/png.mjs`).
- Replicate make.fun's scale screen (`program/generator/subject/scale.mjs`):
  colour-type reduction (palette ≤256 colours, grey, grey+alpha, RGB/RGBA,
  single-value tRNS key), per-row filter choice (fixed 0–4, minsum, pairs,
  brute-force-by-deflate), screened at zlib level 6.
- Extra vs scale: an extra palette order (first-occurrence) and, for the
  winning filtered stream, re-encode at zlib level 9 trying several
  settings and keeping the smallest.
- **v2 change only:** final zlib settings now try memLevel 5 and 6
  (strategy 0, plus memLevel 6 strategy 1) first, keeping memLevel 8/9 as
  fallback. Measured on the practice set: memLevel 5/6 beats 8/9 on every
  image (see below). 6 settings total, same count as v1.
- Time guard: brute force allowed while elapsed < 22 s (or first 2 images).

## Practice-set results (grade-local, --driver process, two executions)
| image | theme | v2 bytes | v1 bytes | v2 pts /1000 | v1 pts |
|---|---|---|---|---|---|
| i001 | flat | 12,309 | 12,496 | 727.6 | 718.4 |
| i002 | rich | 51,206 | 51,852 | 713.4 | 705.5 |
| i003 | alpha | 105,261 | 106,644 | 682.9 | 674.4 |
| i004 | grey | 105,209 | 105,605 | 698.7 | 696.3 |
| i005 | flat | 16,335 | 16,553 | 750.0 | 742.2 |
| i006 | rich | 177,553 | 178,840 | 694.5 | 689.9 |
| i007 | alpha | 60,503 | 60,890 | 705.9 | 701.9 |
| i008 | grey | 24,539 | 24,897 | 723.1 | 714.2 |
| **Total** | | | | **5,696.0 / 8,000 (avg 712.0)** | **5,642.7 (avg 705.3)** |

- v2 gain: **+53.4 points (+0.95%)**, 4,862 fewer IDAT bytes in total.
- Baseline fixed-paeth 1.0.0: 3,363.2 / 8,000 (avg 420.4). Entry beats it on
  every image, so it qualifies for a paid place (grade-local: eligible
  "ranked yes, prize yes").
- Runtime: 14.8 s for 8 images locally, single run (v1: 13.3 s); grader is
  ~2x slower, so ~30 s estimated vs the 60 s wall — inside budget.
- Two runs byte-identical (grade-local: L1 regrade reproduced byte for byte).
- All outputs exact pixels (0 differing pixels, checker `points()`).

## Gemini's 7 questions — answered by measurement (practice set)
All in `/tmp/exp/` (analyse.mjs, exp2.mjs/exp2b.mjs, exp3.mjs, exp4–8.mjs).
(a) Filter winners per theme (whole-image candidates, L6 then L9, file bytes
= IDAT + 57 + PLTE/tRNS chunks):
- flat (i001/i005, palette): fixed filter 0 wins (13,490 / 18,612 L6) and
  equals v1's brute outcome (brute picks 0 on almost every row).
- rich (i002/i006, Type 2): fixed 0 wins i002 (55,006 L6); i006 per-row
  sticky-pairs is marginally best (185,153 L6) but only 130 bytes better
  than v1 at L9.
- alpha (i003/i007, Type 6): fixed filters are all bad (i003: 108k–203k);
  per-row brute/sticky wins i003 (106,644 v1); fixed 0 wins i007 (60,890).
- grey (i004/i008, Type 0, NOT palette): per-row brute wins i004 (105,605
  v1; fixed 0 is 171,887); fixed 0 wins i008 (24,897).
- Whole-image filter chosen by total bigram/minsum score, and
  sticky-pairs/minsum (5/10/20% thresholds): NO general win. Sticky gains
  2 bytes (i003) + 130 bytes (i006) and loses 3,568 bytes on i004 and
  ~2,000–4,000 on i002/i007. Net < 1 point. NOT implemented.
(b) Transparent pixels (i003/i007): A=0 pixels are 91,164 / 170,866 and
  **all RGB 000000** (single distinct value); partial-alpha pixels are
  74,276 / 55,066 with 115 / 147 distinct alpha values. Only 17.9% / 26.2%
  of pixels are grey, so Type 4 (grey+alpha) does NOT apply, and there is
  nothing to gain by zeroing A=0 RGB (already zero). TransparentKey is null
  (partial alphas exist). Gemini's Type 4 claim: falsified for this set.
(c) Palette adjacency sorting (greedy nearest-neighbour by spatial
  adjacency, word-keyed; both last-placed and placed-set variants) vs
  first-occurrence/count/luminance, under the winning filter (fixed 0):
  i001 +7 / +1 bytes, i005 +1 / +1 bytes — i.e. ~0. Under the losing
  per-row brute path it wins up to ~200 bytes on i005, but brute itself is
  worse than fixed 0 there. NOT implemented.
(d) Current (v2) per-image bytes vs baseline: see table above. v2 beats
  baseline by 2,333 points total (5,696.0 vs 3,363.2).

## What was tried and did / did not help (v2 iteration)
- Helped (+53.4 pts): zlib memLevel 5/6 at level 9. v1 only tried memLevel
  8/9; a full sweep (memLevel 1–9 × strategies 0/1/2/4) showed memLevel 5
  best on i001/i004/i005/i008 and memLevel 6 best on i002/i003/i006/i007.
  Runtime cost ~+1.5 s local. Kept.
- Did NOT help (reverted / not implemented):
  - Sticky-Bigrams / whole-image filter: see (a) above, net < 1 point,
    hurts i004 badly. Not implemented.
  - Palette adjacency sorting: see (c) above, ~0 under the winning filter.
    Not implemented.
  - Z_SYNC_FLUSH block splitting (2 blocks): total −603 bytes vs memLevel 5
    strategy 0 alone, but +88 bytes vs the best memLevel 5/6 × strategy
    0/1 settings, and inconsistent per image (−472 on i006, +81 on i005).
    Not implemented.
  - Zopfli-style optimal-parse DEFLATE (DP, fixed-Huffman cost model,
    hash chains, max chain 32): prototype on i001 extrapolated to
    **~220 s per image** in JS and its cost model was 2–4× worse than
    zlib-9 on the test slice — Gemini's timing (350–600 ms/iter for a
    3.69 MB stream) was wrong by ~100×. The filtered streams are
    0.92–3.69 MB each (17 MB total), so a full DP rewrite cannot fit the
    60 s wall. Abandoned with measured evidence; zlib-9 fallback kept.
  - v2 (earlier round): top-3 L6 candidates re-encoded at level 9 plus
    extra palette orders — +0.1 pts for 13.6 s → 32.1 s runtime, reverted.
- Not tried: brute-force trials at zlib level 6 instead of 4 (would cost
  ~2× brute time for an unknown, likely small, filter-choice gain).

## Status / next step for the top-level agent
- NOT submitted, NO GitHub repo created, NO wallet keypair touched.
- The top-level agent must bundle with `--muse-usage` (usage rows for this
  subagent's session) and submit; the transcript gate runs at submission.
- v2 is the final entry unless the top-level agent wants the level-6 brute
  trial above; it is not expected to move the score materially.
