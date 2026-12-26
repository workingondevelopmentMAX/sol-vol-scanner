# Decision log

Newest first. Each entry: what was decided, and why. Numbers are from the analysis at the time.

### 2026-12-04 · Expiry calendar: the next month-end appears a week after the last one expires
After the 2026-11-27 month-end expired, the stored chains of 11-28 to 12-03 listed only one month-end (Dec 25) plus
the quarter-ends (Dec 25, Mar 26). The January month-end (2027-01-29) first appeared on 2026-12-04, together with the new
Dec 18 weekly: seven days after the previous month-end expired. `[backtest.calendar] listing_lag_days = 7` in
`strategies/debit_spreads.toml` now models this: the furthest month-end (and, by assumption, the furthest quarter-end)
is listed only 7 days after the previous one expired. The model then matches every stored chain (2026-11-19 to
12-04) for month- and quarter-ends. One observation only; to be rechecked at the next month-end (2026-12-25).
Effect, debit spreads "as written": practice 4 trades +$421 -> 3 trades +$1,332; unseen 8 trades +$1,225 -> 8 trades
**-$689** (weekly buying with the same money -$2,866). **Not passed** (total must be above 0). Two +$1,000 unseen wins
(entries 2025-09-27 and 2025-12-27) disappear: on those days the 60-day expiry was not yet listed, so the trade entered
on different days. The result swings this much on entry timing, which says the evidence is thin either way. The
2026-11-27 "passed at the minimum" reading is withdrawn. Debit backtest golden file updated deliberately
(6 trades +$1,424.7 -> 5 trades +$1,349.1). Put spread unchanged (no `[backtest.calendar]`).

### 2026-11-27 · Expiry calendar: a month-end on the day itself still counts
On 2026-11-27 (the last Friday of November) the stored chain, fetched at 02:24 UTC, still listed that day's 08:00
expiry and did not yet list the January month-end; the model had added January a day early. The calendar rule in
`engine.listed_expiries` now counts a month- or quarter-end falling on the day itself towards the limit (the daily
check runs before that 08:00 close), so the model matches Deribit again. The quarter-end case is assumed to work the same
way (not yet seen). This is a realism fix found by new data, not a tuning step, but it changes debit spread
results, all from last-Friday entry days that now enter a day later: practice 4 trades +$416 -> 4 trades +$421; unseen
7 trades +$1,199 -> 8 trades +$1,225 (weekly buying with the same money -$2,272 -> -$2,597). That reaches exactly the
8-trade minimum, so the pass rule now reads "passed". Because the fix came after v2's results were seen, and the
pass is at the bare minimum, this is weak evidence; `go_live = false` keeps it in testing either way. The put spread is
unchanged (it has no `[backtest.calendar]`). Debit backtest golden file updated deliberately.

### 2026-11-21 · Debit spreads v2: Deribit's real expiry calendar; held in testing
The owner chose to keep the debit spreads in testing and to make the backtest's model chain use the expiries Deribit
really lists for SOL. Seen in the stored chains of 2026-11-19/20/21: Fridays up to about 15 days away, the last Friday
of this month and next month, and the next two quarter-ends (late Mar, Jun, Sep, Dec). Daily expiries are left out.
v2 of `strategies/debit_spreads.toml` changes only that calendar (committed before the re-run) and adds
`go_live = false` (owner decision: paper trades only, even if it passes). Result on the same windows as v1, whose
results were already seen (so a weaker test): "Strategy file as written" kept by the 5-trade fallback (60 days 4,
90 days 3, outright 4 practice trades); unseen 7 trades, +$1,199 per $1,000, weekly buying with the same money
-$2,538 -> **not passed** (needs 8 trades). Practice 4 trades, +$416. v1 for comparison: unseen 8 trades, +$1,308.
Frozen-slice golden: 7 trades / +$1,532.5 -> 6 / +$1,419.1.
Calendar check over more days (to 2026-11-26): month-end and quarter-end expiries match every stored day; weeklies are added irregularly (from 11-21 to 11-26 Deribit listed only two Fridays, never the one 15 days out), so the model may list one weekly Deribit has not listed yet. Debit spreads never use expiries under 23 days, so their results are unaffected; the put spread follow-up must model weeklies more carefully (its window starts at 14 days).
**Put spread affected too, not changed yet:** its model still assumes an expiry every Friday out to 70 days. Re-priced
on the real calendar (measured, not committed), the live 2x rule goes from 11 trades +$316 | 11 trades +$111
(practice | unseen) to 14 trades -$1,003 | 14 trades -$349. To be handled in its own pull request with the owner.

### 2026-11-20 · Debit spreads on cheap-IV days built and tested (step 5.2)
Rules, variants, the version-selection rule (practice period only) and the pass rule (unseen period: at least
8 trades, positive total, beats weekly buying) were committed before any result was run. Direction: bullish
= call spread, bearish = put spread, neutral = both at half size; with no direction factor passing, the
reading is neutral unless the owner's view is strong enough. Budget: one trade per month, reference $1,000
(1% of a $100,000 reference portfolio). Chosen version: "Strategy file as written" (60-day spreads) because three
of the four candidates had fewer than 5 practice-period trades (60 days 4, 90 days 3, outright 4), so the 5-trade
fallback applied. Unseen result: 8 trades, +$1,308 per $1,000, 88% won, worst -$819; buying SOL weekly with the same
money (8 x $1,000) lost -$2,654 -> passed, so it can show as a live idea on CHEAP days. Caveats: about 4 and 8 trades,
model prices only; paper trades are now recorded daily from real quotes. Most of the unseen gain came from two
months where SOL swung both ways and both sides doubled (+$1,000 each); the pass needs exactly 8 trades and the
"beats weekly buying" bar was low because SOL fell. Because no view was recorded in the past and no direction factor
passed, every backtest day read neutral, so "as written" equals "Both sides always" in the backtest.
Found after the run (rules unchanged): the model chain assumes an expiry every Friday out to 120 days, but on
2026-11-19/20 Deribit listed SOL expiries 1-15 days, 36 days and 127 days only, none 45-75 days out. Live, the rule
will often find no expiry in range, and past results assume trades that often could not have been placed. Also
fixed before merging (no result change): the printed "close by" date now matches the day the engine closes.
Implementation details decided while building (not in the rules file): if one side of a both-sides entry finds no
valid spread, the other side is still bought at its own half share. The put spread file gained `type` and
`budget_pool` labels (no rule change; fingerprint 56febf4a1a57 -> 233c7ae8c899, results identical).

### 2026-11-20 · Direction signal built and tested (step 5.1)
Factors trend, momentum, drawdown and crash/fear were tested against SOL's next-30-day move with a pass rule
set in advance (bullish minus bearish at least +5 points in both periods, at least 4 non-overlapping 30-day
periods per state). Result: none passed. Trend: -21.1 points in practice (SOL above both averages was followed by
-17% on average; only 3 bearish periods), +0.6 unseen. Momentum: -11.0 | -0.6 (backwards in practice).
Drawdown (deep dip = bullish, owner's choice): +16.5 in practice but -1.9 unseen. Crash/fear (fear days vs all
other days, owner's choice): +10.9 | +18.7 points, but only 6 fear days in each period, i.e. 4 and 2
non-overlapping fear periods, so it fails the 4-period rule in the unseen period; the most promising factor, to
watch as fear days accumulate (rules unchanged: no tuning after results). Baseline (always neutral): average
next-30-day move +2.6% practice, -2.1% unseen. Skew and term structure are recorded daily
from stored chains but cannot be tested yet. The owner's view (view.toml) is now recorded every day in
data/view_history.csv, and tilts the reading by 0.15 per strength point (reading bullish at +0.25 or more, bearish
at -0.25 or less, so a strength-1 view alone stays neutral). No live trade uses direction yet.
Caveat: the unseen period's SOL path was already known, so this is a weak test; forward recording is the
real one. The rules file was committed on its own before any result was run.

### 2026-11-20 · Put spread stop moves to 2x the credit (strategy version 2)
The owner switched the stop from a loss of 1.5x the credit to 2x (buy-back at 3x the credit instead of
2.5x). Why: 2x was the only declared version that made money in both periods (practice +$316 over 11 trades,
unseen +$111 over 11, per $1,000 risked per trade); 1.5x lost -$1,268 in practice. Trade-off: fewer
stop-outs on temporary dips, but a bigger loss each time the stop fires. Caveats: small samples, all model
prices (no real stored quotes yet), and the unseen period has now been used to choose, so the fair test of
this rule is new days from 2026-11-21 onwards. The old rule stays on the Lab page as
'Stop 1.5x (rule until 2026-11-20)'.
Effect on the exit plan (same trade picked, entry and strikes unchanged): on 19 Nov's stored prices
(25 Dec 66/60 spread, credit $0.98) the SOL price stop moves from $66.18 to $63.13, the loss if the stop fires
from $279 to $372, and the win rate needed to break even from 75% to 80%. Rules fingerprint 26b253abbac9 ->
56febf4a1a57. Golden files regenerated: sample-day price stop 119.4379 -> 115.642; frozen-slice backtest
18 trades / -$1,147 -> 15 trades / +$437 (practice 14 / -$1,268 -> 11 / +$316; unseen part unchanged at
4 / +$121).

### 2026-11-19 · Strategy Lab page
A second page, lab.html, shows the full backtest for every strategy on the menu: every declared version
in the order written in its strategy file (never ranked by results), practice and unseen periods side by
side, running result and drawdown charts with benchmarks (holding SOL, buying weekly), results by
entry-day conditions, and a trade list with a price chart per trade. Not-built strategies are listed with
the scorecard they will be judged on. Why: one place to judge rules consistently without picking
winners in hindsight. Display only: suggestions, rules and backtest results are unchanged.
Today: 9 versions of the bull put spread; only "Stop 2x" made money in both periods (+$316 practice, +$111
unseen, per $1,000 risked per trade); 0 of 25 live-rule trades (0 of 499 across all versions) used real
stored quotes, the rest model prices. Each period's running result starts again from $0 (owner's choice), so each
line ends at that period's total. Not built: a link from each trade to the daily page's IV chart at that date
(the daily chart cannot open at a chosen date); the trade's own price chart covers it.

### 2026-11-19 · Daily page: at a glance, evidence, for and against, similar past days
The daily page now lists every strategy on the menu with today's status, and each suggested trade shows its
rule's practice-period and unseen-period results side by side, an evidence label, rule-based cautions, and
results on past days with similar entry conditions. Settings confirmed by the owner on 2026-11-19
(config.toml [report]): caution when SOL moved more than 15% in 30 days; a past day is similar if its 30-day
SOL move was within ±10 points of today's and it had the same IV verdict; fewer than 5 similar days =
'too few to tell'; fewer than 20 held-back trades = 'thin evidence'. Display only: suggestions, sizes,
exits and conviction are unchanged. Today's example: the 25 Dec 66/60 bull put spread (IV RICH, 63rd percentile,
conviction Medium 54/100) shows "Thin evidence, mixed results" (practice period -$1,268 over 14 trades, unseen
period +$288 over 11) with four cautions (SOL -30% in 30 days, cushion 0.7x a typical move, thin evidence, lost in
the practice period), and 6 similar past days (RICH, 30-day move between -40% and -20%): 4 won, 2 lost, -$192 in
total per $1,000 risked. "SOL's 30-day move" is measured the same way for today and for past entry days (index
price vs 30 calendar days earlier, from data/iv_history.csv). The daily job refreshes these sections after the
backtest (`python report.py`) so the evidence and the "older rules" check are current.

### 2026-11-19 · "Thin evidence" threshold confirmed at 20 held-back trades
The owner confirmed `held_back_thin_below = 20` (`config.toml` `[report]`): a rule with fewer than 20 trades in the
unseen period (held back) is labelled "thin evidence". Today every bull put spread variant is thin (10-13
held-back trades). Display only: no trading rule changes.

### 2026-11-19 · Dashboard shows the evidence behind each idea, for every strategy on the menu
The site will list every strategy in docs/STRATEGIES.md with today's status (suggested, no trade, wrong
market conditions, or not built yet), and show each suggested rule's results in the practice period
(in-sample) and the unseen period (held back), a fixed evidence label, and results on past days with similar
entry conditions. 'Similar' means conditions on the entry day, never what happened afterwards. Why: the page
showed a conviction score but not the track record. The live rule lost $1,268 per $1,000 in-sample (14 trades)
and made +$288 held back (11 trades), and the page never said so. Display only: no trading rules change.
The 'thin evidence' threshold (20 held-back trades) was a starting value; confirmed the same day (entry above).
"IV fair: no options trade" counts as live (the scanner already suggests nothing on FAIR days). If the daily
backtest fails, the scan and dashboard still publish and the last evidence stays up.

### 2026-11-19 · Testing rules set in advance (step 3)
What the backtest compares now lives in the strategy file: `[[variants]]` (9 entries: the 7 exit-rule variants,
"no rich filter" and "overlapping") and `[evaluation]` windows, in-sample 2024-06-01 to 2025-06-30 (the period the
rules were chosen on) and held back 2025-07-01 onwards. Each variant runs once over all of history; a trade counts
in the window of its entry day (one no-filter trade on 2024-05-31 is before both windows). The 12 other
combinations the old code printed (every exit variant without the rich filter, and overlapping) were dropped;
any can come back as one `[[variants]]` entry. Trades are identical to before: only the reporting changed.
First results, per $1,000 max loss per trade (in-sample | held back):
as written -$1,268 over 14 trades | +$288 over 11; stop 2x +$316/11 | +$111/11; stop 3x or no stop with no time
exit -$675/10 | +$1,278/10 (all 10 won); no stop, close 7 days out -$200/11 | +$738/10; no rich filter
-$1,849/23 | -$2,980/32. Holding $1,000 of SOL: -$90 | -$495; buying it weekly instead: -$66 | -$300. The held-back period was good for selling puts on
rich days but small (10-13 trades). Only stop 2x made money in both windows, modestly; the no-stop variants did
best held back but lost in-sample. Strategy version stays 1:
the trading rules did not change (the fingerprint did, because the file did).

### 2026-11-19 · Strategy menu agreed (see docs/STRATEGIES.md)
Rich IV: bull put spreads, bear call spreads, iron condors, and a zero-cost hedge for core SOL near highs. Cheap IV:
buy call or put debit spreads (or a no-direction big-move trade). Plus an accumulation helper. Direction combines a
data signal (factors: trend, momentum/drawdown, options-market signals, crash/fear; kept only if they help on
held-back data) with the owner's view in `view.toml` (direction, strength 1-3, expiry). Past views cannot be
backtested, so the view is recorded daily from now on. Big-move budget confirmed by the owner: at most 1% of
portfolio per month. Left to testing: debit spreads vs outright options, and 30/60/90-day horizons.

### 2026-11-19 · Fixed, recorded data (step 2)
Each daily scan stores the SOL option chain in `data/chains/YYYY-MM-DD.json.gz`: SOL options only, only the fields
the engine reads, about 30 KB a day. The first snapshot of each UTC day is kept and never overwritten, so a stored
day (and its fingerprint) never changes; later runs the same day (e.g. after a push) leave it alone. Files are
written reproducibly (sorted keys, gzip without a timestamp). On days with a stored chain the backtest picks the
trade from real quotes and values open trades from real quotes (short put's offer, long put's bid, short put's
mark for the stop); if a leg is missing that day it falls back to the model. The backtest ignores
`config.local.toml` so a laptop and the cloud always get the same result, and lists the SHA-256 of every input
file. At the time of this change no chain was stored yet, so every backtest number stayed exactly the same.

### 2026-11-19 · Private settings stay on the laptop
`config.local.toml` and `my_premium_log.local.csv` are git-ignored. When `config.local.toml` exists, a laptop run
starts from the latest shared history, writes to `private/` and `site/data/private/`, and the dashboard shows a
"Private view". Why: the repository is public, and real sizes and trades should never be published.

### 2026-11-19 · One engine, rules in strategy files (step 1)
Live scan and backtest both call `engine.decide()` / `engine.manage()`. Verified: on a stored live snapshot and
the sample day, suggestions, sizes, exit levels and conviction were identical before and after. The backtest's
numbers changed because it now picks exactly the trade the live scanner would (before, it used its own simpler
choice), which showed how fragile 20-25 trade samples are.

### 2026-11-18 · Backtest of the put spread exit rules
Rich days only, one trade at a time, June 2024 to Nov 2026, per $1,000 max loss (engine-based, 2026-11-19 run):
current rules (take profit 50%, 1.5x stop, close 7 days out) 25 trades, 72% wins, average -$39, total -$980;
2x stop 82%, +$19, +$426; 3x stop or no stop with no time exit 90%, +$30, +$604. Every variant lost money without
the rich filter. Conclusions: keep the rich filter; the 1.5x stop turns temporary dips into losses (SOL often
recovered); results are small-sample and model-priced, so exit rules are not changed until held-back testing.
SOL fell from about $154 to $72 over the period, a hard test for bull put spreads.

### 2026-11-18 · Realistic expectations
The best variant made about $49 per $1,000 risked per trade (roughly 10 trades a year): an optimistic ceiling
chosen with hindsight. Put spreads are a small, optional helper; the tool's main value is discipline (saying
no on most days). The owner's main goal (SOL accumulation) is better served by automatic buying rules.

### 2026-11-18 · Vol jump assumption stays at 1 point per 1% drop
Measured from history: SOL drops of 0-15% over 5 days moved 30-day IV by roughly -3 to +4 points (flat);
drops of more than 15% lifted IV by +15 to +17 points. So 1 point per 1% is right for crashes and cautious for
ordinary dips. Using 0.3 instead barely changed backtest results.

### 2026-11-17 · Rich/cheap uses the last 12 calendar months
Earlier code used the last 365 readings, which, with a gap in the data, compared today with expensive 2024
prices and wrongly showed FAIR (39th percentile). Now the window is calendar-based, for today and for every day's
chart shading. Minimum 60 days of IV in the window before percentiles are used (otherwise IV / realised vol).

### 2026-11-17 · History backfilled from public trades
`history.deribit.com` keeps every trade; each option trade carries its IV. Daily 30-day ATM IV is estimated as the
weighted median of near-the-money SOL trades with 7-60 days to expiry. Result: every day from 2024-05-31 filled
(901 days). The main API only keeps recent trades, which is why the first attempt found almost nothing.

### 2026-11-17 · No SOL DVOL
Deribit's volatility index endpoint accepts only BTC, ETH, USDC, USDT, EURR. The scan still asks once a day
(harmless) and would merge SOL DVOL automatically, scaled to ATM IV, if it ever appears.

### 2026-11-17 · Public repository, reference sizing
GitHub Pages is free only for public repositories (private Pages needs an Enterprise organisation even on paid
plans). The public copy sizes every trade at $1,000 max loss ($3,000 total) so figures scale by mental maths.

### 2026-11-16 · Exit plan design
Both stops buy back only the short put (the long put can only gain as SOL falls). Price stop on the SOL index,
backup stop on the short put's mark price, take profit as a resting limit, time exit 7 days before expiry.
Stop-limit, reduce-only, good-till-cancelled. On Deribit a buy triggered by SOL falling may be a "take" order
type: to be verified on the test site before any automation.

### 2026-11-16 · Conviction score
0-100 from: options expensive (30), cushion before a loss vs a typical move (25), credit vs width (20),
liquidity (15), depth of IV history (10). High 70+, Medium 45-69, Low below 45 (= skip). Capped at Medium while
fewer than 60 days of IV history exist.

### 2026-11-15 · Credit rule 12% of width, not 25%
A put spread with the short put near -0.20 delta typically pays 10-17% of its width; 25% would need a much
closer short strike or extreme IV, so the scanner would almost never suggest anything.

### 2026-11-15 · Standard library only
No pandas/numpy/YAML so the laptop needs only Python, nothing to install. Settings in TOML (`tomllib`).

### 2026-11-14 · Strategy direction
Defined-risk spreads only. Four setups explored (bull put spread for income, bear call spread near highs,
zero-cost put-spread-financed call spread at lows, zero-cost call-spread-financed put spread at highs).
Version 0 implements only the bull put spread, read-only.
