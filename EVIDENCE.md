# Technical Evidence Index — Clutch Arena

One page, every technical claim mapped to something you can check yourself.
All numbers below were verified by re-running the checks (logic tests and
syntax checks re-run 2026-12-24 after the Rider accessibility fix below; the browser suite's last full run was
2026-11-25).

## Test evidence

| # | Claim | Evidence | How to reproduce |
|---|---|---|---|
| 1 | 90 automated logic tests pass | `tests/test-logic.js` — RNG determinism, spawn plans, scoring, ranks, seed handling, expiry, record validation, tie ranks | `node tests/test-logic.js` → **90 passed, 0 failed** (re-run 2026-12-24) |
| 2 | Controller / rank tests pass | `tests/test-controller.js` | `node tests/test-controller.js` → "Controller rank tests passed" (2026-12-24) |
| 3 | Haptic feedback tests pass | `tests/test-haptics.js` — hit/miss/damage pulses, attract-mode suppression | `node tests/test-haptics.js` → "Haptic feedback tests passed" (2026-12-24) |
| 4 | All JS files parse clean | `js/*.js` (6 modules) | `node --check js/*.js` → all OK (2026-12-24) |
| 5 | 41-check headless-browser regression passes | `cdp-tests/results.json` (kept in the project workspace, not this repo): 5 rounds — solo 19, duel 7, display 6, attract 5, narrow 4; all PASS, last full run 2026-11-25 | Chrome on port 9222, then `CLUTCH_BASE_URL="file://…/clutch-arena/index.html" node run-all.js --round all` in `cdp-tests/` |
| 6 | Balance tuned by simulation, not guesswork | 7 tuning variants (A–G), **10,500 simulated games** — round 1 (A–E): 7,500 games; round 2 (F–G): 3,000 games; 500 games per tier per variant, 3 tiers (slow/mid/fast). Winner V-G: slow clear 52.8%, mid 100%, fast CHAMPION 28% | Method in `POLISH-AUDIT.md` §6 (project workspace); simulator `sim/simulate.js`, data `sim/results.json` / `results.csv` — the simulator reuses the game's own `buildPlan` / `scoreForHit` / `rankFor` code |
| 7 | V-G verified in a real browser | 30 real browser games (2 batches × 3 tiers × 5): merged medians 5,767 / 8,324 / 9,791 (slow/mid/fast); slow victory 10/10, fast CHAMPION 1/10 | `cdp-tests/results-validate-batch1.json` and `results.json`; method in `POLISH-AUDIT.md` §6.4 |
| 8 | Duel fairness is seeded, not luck | `js/rng.js` (mulberry32); both duel players get the exact same target sequence from one seed; spawn times come from the plan (`spawnAt = roundStartAt + ev.at`), so a slow frame can't desync the two players; seed 0 is handled explicitly | CDP duel round (check 5 above): both scores auto-recorded exactly once; see `REVIEW-JUNIE.md` findings #10–#12 for the bugs this fixed |
| 9 | Scan-to-play QR is real and verified | `assets/qr-play.png` (492×492, error correction Q, 629 bytes), generated offline with segno and decode-verified with jsQR to the play URL | CDP solo + display rounds check the QR image loads with alt text on both screens |
| 10 | Haptics are capability-gated | Hit 15ms / miss 25ms / damage 60ms; no vibration on desktop or in attract mode | `js/game.js` `_vibrate()`; `tests/test-haptics.js` |
| 11 | Offline-first is structural, not a claim | Zero dependencies, pure static site; scores in localStorage; booth display syncs via BroadcastChannel; no server, no account | Load the page from `file://` with no server running — the CDP suite does exactly this |
| 13 | Rider accessibility fix (late addition, 2026-12-24) | JetBrains Rider 2026.3.2 on the author's Windows PC: lost-HP plates got a striped pattern + border (not color-only) in `css/style.css`, and `#hud-hp` got `role="img"` + `aria-label="Health X of 3"` in `js/main.js`; screenshots of the edit taken on the author's PC at the time | Open the live demo, lose HP, inspect `.hp-plate.lost` and `#hud-hp` |
| 12 | Junie review: 26 findings, 21 fixed | `REVIEW-JUNIE.md` — 9 correctness/data-integrity fixes, 12 UX/accessibility fixes, 5 documented accepted limitations | Full story in `AI_SHOWCASE.md` |

## What this does NOT prove (honest boundaries)

- **No real booth deployment yet.** All "booth-ready" evidence is simulation,
  scripted browser bots, and the author's own playtest (two full phone runs on
  2026-12-20: 8,714 and 8,907 points). No multi-player or booth-crowd playtest
  has been done; no photos or video of a real booth setup.
- **No assistive-technology testing.** Screen-reader testing has not been
  performed; the only real-device touch testing is the author's two phone runs
  (2026-12-20). The game is pointer-only by design
  (see `REVIEW-JUNIE.md`, accepted limitation #19).
- **Local scores are not tamper-proof.** Anyone can edit localStorage. There is
  no anti-cheat claim; the boards are for a staffed booth, not an open online
  leaderboard.
- **JetBrains Rider was introduced late (2026-12-24), for one accessibility fix.** The game was built and reviewed with Junie CLI; Rider was only used afterwards to edit the two HP-indicator changes above. No broader Rider workflow is claimed.
- **JetBrains Air was evaluated, not used.** The Air Gateway login could not
  complete from this machine (registration endpoint timeout, 2026-11-25). No Air
  usage is claimed anywhere. Junie CLI did the review/fix rounds; Rider did the late accessibility edit.
- **The demo video (v2) predates the Round C update.** It does not show the QR
  codes or the booth call-to-action; a v3 re-record is planned after the January
  freeze.

## Where the rest lives

- `METHODOLOGY.md` — approach and balance method, in this repo.
- `AI_SHOWCASE.md` — the full JetBrains/Junie workflow story, in this repo.
- `REVIEW-JUNIE.md` — the full review with all 26 findings and the 5 accepted limitations.
- `POLISH-AUDIT.md`, `sim/`, `cdp-tests/` — kept in the project workspace
  (`~/workspace/cloud9-hackathon/`), not in this repo; the results files above are
  the records.
