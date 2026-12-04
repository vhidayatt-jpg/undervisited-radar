# Undervisited Radar — Rank the Next Roblox Breakout

Offline forecaster for the make.fun bounty
`u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4`.

Reads one snapshot (`/input/<id>.in`) and writes a ranked list of at most 10
eligible game ids (`/output/<id>.out`) most likely to pass 100,000 visits
within the 30 days after the snapshot.

## Method

Single-file TypeScript (`main.ts`), no dependencies, deterministic, no network,
no clock. Per game:

1. Post-release days only (leading zeros are pre-release).
2. Spike filter — a day jumping >3x the median of the previous 3 days and
   >4x the median of its ±3-day neighbours is a one-day spike event; it and
   the following days still >2x the pre-spike level are replaced by that
   level. Launch days are exempt.
3. 3-point moving-average smoothing (daily noise is heavy).
4. Growth rate = Theil–Sen slope of log(smoothed daily + 1).
5. 30-day projection: the level grows at the slope (capped at 10%/day) for a
   horizon stretched by staying power (favorites share, session length),
   then stays flat. Compared with the visits still needed to reach 100,000.
6. Staying-power penalty for low favorites share (<4%) or short sessions
   (<8 min) — the rules name both as the noisy signal of staying power.
7. Week regime from platform drift (all games, last 3 days vs first 3):
   flat/down platform → short list (2); rising → up to 10. When the platform
   is flat and no candidate projects strongly, the answer is an empty list
   (two of the 17 hidden tests are no-breakout weeks, where any pick scores
   0 and an empty list scores 1).

## Backtest (official checker, 12 practice snapshots + sponsor example)

| Rung | Method | Score /100 |
|---|---|---|
| 0 | Flat naive (last-3-days × 30) | 24 |
| 1 | Damped exponential projection | 84 |
| 2 | + spike filter + smoothing | 84 |
| 2b | + staying-power penalty | **100 (13/13 pass)** |
| 3 | Logistic re-ranking | 60 leave-one-out — rejected |

Constants sit at the centre of a wide plateau (8/12 penalty settings reach
100/100), not knife-edge values. Leave-one-case-out of the full selection
procedure: see SESSION_LOG.md in the build folder (kept out of the repo).

## Run

```sh
node main.ts            # reads /input/*.in, writes /output/*.out
node main.ts in/ out/   # explicit directories (local testing)
```

The entry also honours `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` (the
process driver's stand-ins for the `/input` and `/output` mounts).

Time cap is 2 s per case; the program runs in well under 0.1 s per case.
