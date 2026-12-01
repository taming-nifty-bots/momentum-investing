# ETF Momentum Rotation - Live (Dhan)

A live-deployable port of the validated **"Final" ETF Momentum Rotation strategy**
(backtest config `21 / 4 / 7`, trailing 8% stop, no mid-month refill). Same stack
as the author's other live strategies: **Dhan via the
`tamingnifty` package** with **MongoDB** as the ledger, split into two small,
self-contained, scheduled container jobs.

> **Live preparation approved November 24, 2026; orders remain disabled.**
> The owner explicitly approved an exception to the unmet 100-forward-trade
> requirement. This is not evidence of profitability. Both jobs default to
> `live_trading=false`; switching both to `true` selects an empty, separate live
> ledger with a **Rs200,000 total strategy budget**, including estimated charges.
> No live signals or orders run before **December 1, 2026**.

## December live handoff

- Keep `live_trading=false` on both Azure jobs until funding and broker setup
  are ready. To activate, set **the same flag to true on both jobs**, signal first,
  before the morning signal schedule. No code change or ledger reset is needed.
- Paper collections remain `etf_positions_<user>`, `etf_state_<user>` and
  `etf_orders_<user>`, with their existing Rs400,000 base.
  Live uses the corresponding `<user>_live` suffix and a separate execution guard.
  Never copy paper holdings, P&L, targets or rebalance stamps into the live ledger.
  Switching back to false selects paper; it does **not** liquidate live holdings.
- First eligible session is December 1, subject to the verified NSE calendar.
  Schedules are signal **08:05 IST**, executor **09:20 IST** (03:50 UTC).
  The signal must complete successfully that morning before orders are allowed.
  A missed first session can retry later; no mid-month refill after completion.
- Rs200,000 is the entire budget, not Rs200,000 plus fees. Freed cash is split
  across eligible missing targets; four names initially receive about Rs50,000
  each. Fewer names can receive larger allocations, up to almost the full book.
  Retained winners are neither trimmed nor topped up.
- Live buys reserve a 1% price move plus entry charges when sizing, then use a
  fresh depth-priced CNC LIMIT, bounded by their cash allocation and original
  1% entry price cap. There is no preparation or BUY cancellation deadline.
  BUY and SELL monitor/reprice the same order until broker terminal status or
  an error, rather than stopping after a ten-second monitoring pass.
  Unresolved pending/partial fills after interruption,
  submission ambiguity or failed writes stop the durable guard for manual
  reconciliation; they are never automatically treated as zero-fill failures.
- After each successful live BUY or SELL, persist the fill/position/accounting
  and notify, then sleep30 seconds before continuing. Skips, rejections,
  unresolved orders and paper simulations do not get this completion pause.
- An order intent (including correlation ID and prepared LIMIT policy) is saved
  before submission in the existing live orders collection. Broker responses
  are persisted before the batched Slack timeline. Errors are immediate.
- Live data never falls back to the last daily close for order sizing. The signal
  requires completed candles from the previous NSE session for all candidates
  and holdings; the executor refuses a stale/missing daily completion stamp.
  Same-day reruns after a recorded sale cannot reuse T+1 proceeds.
- Before activation, verify at least Rs200,000 settled, unencumbered funds,
  no unreconciled existing ETF holdings/orders, Dhan CNC delivery-sale
  authorization and the job's static egress IP whitelist. Broker fills, these
  account prerequisites and contract-note charges remain unverified by offline tests.
  Existing blocked tax classifications and provisional DP charges remain unchanged.

### Quote429 retries (December1)

Momentum opts into the shared `tamingnifty`2.4.9 quote retry policy:
five total attempts, waiting10/20/40/80 seconds after rate limits.
The same policy applies to fresh preparation and same-order repricing,
for buys and sells; no order submission is automatically retried.
Each429 appears in the existing batched order timeline with the configured
delays. Exhausted retries propagate to the existing fail-stop guard.
Quotes remain subject to freshness checks; broker order status is rechecked
before modification. Removing Momentum's deadlines does not remove entry
depth/spread checks, the original1% price cap or cash caps. Invalid entry depth
still requests cancellation and reconciles the result, including partial fills.
The external Azure job timeout and exchange DAY-order lifecycle still apply:
there is no promise of unlimited worker life or a fill. Interruption or API
failure can leave an order live; the guard then requires manual reconciliation.

Interceptor and other default callers retain2/4-second waits. No per-bot
retry loop or shared Mongo limiter is introduced. These longer waits and the
earlier schedule are operational choices, not a guarantee against blocking
or evidence that other bots caused today's429s. Signal timing and strategy
selection/stop/rebalance rules are unchanged.

### Allocated cash and charge accounting

The owner clarified: **use the allocated strategy money**, not the overall Dhan
account balance. `unused_balance` is Rs200,000 plus closed gross P&L, minus all
incurred entry/exit charges and the actual filled cost of active positions.
It includes proceeds of any same-day sale; it is not a broker fund-limit claim.
`available_for_trading` is that charge-adjusted strategy cash, except it is
**zero on a recorded sale day** under the existing no-same-day-entry/T+1 policy.
All entry allocation and live buy cash checks use this field.

Charges on active entries and closed round trips are included exactly once.
Gross `pnl`, itemized `charges` and closed `net_pnl` stay separate; the accounts
snapshot also shows total incurred charges. Summaries lead with net results and
available strategy cash, show amounts to paise, and print the full component
breakdown separately. The owner approved using the canonical conservative
estimates without waiting for contract notes; Slack labels them as **estimated**,
not exact broker fees. November24 primary-source checks confirm Dhan's published
DP tariff is Rs12.50 per instruction/ISIN plus GST, matching the calculator,
along with the delivery brokerage and turnover-charge rates. No account-wide
capital is swept into the strategy.

## November 24 execution and Mongo review

- **30 bot checks** pass, including allocated-cash/T+1 charge accounting and the actual executor module calling the shared
  Dhan HTTP preparation/submission/fill code against mocked responses and the
  actual Slack formatting path. The test covers BUY from asks, SELL from bids,
  broker-average fill prices, gross/net close accounting, persisted results before
  timelines, and no duplicate orders on restart.
- **37 shared execution checks** pass against published 2.4.7: cumulative depth,
  directional tick rounding, spread/depth/circuit checks, partial fills, repricing,
  deadline cancellations and fill races, HTTP429 retries and immediate/batched
  notification behavior. These are offline checks, not real broker fills.
- All **28 universe rows** match the current public Dhan NSE cash master for
  security ID, symbol, one-share lot size and a positive tick. One approved,
  clearly labelled Slack smoke-test was accepted in the momentum channel.
- Review fixed a generated correlation ID longer than Dhan's
  [30-character limit](https://dhanhq.co/docs/v2/orders/) and an unchecked
  executor metadata write. IDs now fit the vendor limit and rebalance stamps
  require acknowledged persistence.
- Keep position history and order/intent history. `plan` is the executable target;
  `meta` controls completion and signal freshness. `accounts` is a derived reading
  cache, not an independent money ledger; it is optional conceptually but the
  current job recreates it. `plan.ranking` and duplicate EOD display fields are
  visibility conveniences, not execution requirements. None was deleted.
  `etf_params` is absent and no longer read; do not recreate it. The parked
  LIQUIDCASE universe row is excluded from selection and harmless to retain.
- Remaining operational limitations: real broker acceptance/fills, CNC sale
  authorization, account funds/holdings and static-IP whitelisting still need
  confirmation before activation. A failed signal/guard blocks automated exits
  as well as entries. The pre-existing 400-calendar-day peak reconstruction can
  forget an older peak on very long-held positions; the current active records
  were entered November 3, so this is a future risk, not evidence of a current
  incorrect stop. No stop-rule change was made in this preparation.

## The strategy (exact rules)

Every number below is a 1:1 transcription of the validated engine (`bt_v2.py`,
`FINALCFG`) and lives as a **constant at the top of the job file** -
`LOOKBACK / N_HOLD / TOP_RETAIN / STOP_PCT / MOMENTUM_MIN` in
`signal/momentum_signal.py`, `START_CAPITAL` in `momentum/momentum.py`. They used
to sit in an `etf_params` document in Mongo, which meant the strategy could be
changed without a code change and without leaving a trace; as constants, git
history is the audit trail and changing one costs a commit and a redeploy. The
universe stays in Mongo - that is data, not a rule.

| Rule | Value |
|------|-------|
| Universe | 27 curated, liquidity-screened NSE ETFs (+ one liquid-cash park) |
| Momentum | close-to-close return over **21 trading days** (candles, not calendar) |
| Eligibility | momentum **strictly > 0**, else not rankable (no SMA regime gate) |
| Holdings | **4**, equal-weight of *freed cash* on entry |
| Retention band | keep a holding while its rank <= **7** (`top_retain`) |
| Bucket cap | at most **one** holding per asset-class bucket |
| Rebalance | **monthly**, first trading session of each month |
| Settlement | **T+1** - if anything sold today, the job stops; the buys land the next session on settled cash |
| Exit (daily) | **trailing stop 8%** below the peak *daily close* (ratchets up only) |
| Fills | every signal is identified on the **close**, filled at the **next open** |
| Mid-month refill | **NONE** - cash freed by a stop waits for the next rebalance |

### Built-in concentration risk (intended, faithful behaviour)

New entries are funded **only** from cash freed at a rebalance (rotate-out
proceeds + idle cash). Retained winners are **never topped up or trimmed**
("let winners run"). A single runaway winner can therefore grow toward ~100% of
the book, and when it leaves ~0 free cash the rebalance buys nothing new. This
concentration partly *drove* the backtest's high CAGR and is a real single-name
risk - the live jobs keep the cash gate exactly, because that IS the validated
strategy. Manage it with **capital size**, not code.

## Architecture: two jobs

The backtest processes each day as **(1) apply stop exits at the open -> (2) on a
month boundary, rebalance**. Live, that is split into two scheduled jobs so
decisions are made on completed candles and fills happen at the next open.

The split is not an even one, and deliberately so: **`signal` decides everything,
`momentum` decides nothing** - except the one thing only it can know, whether the
money actually moved. They never call each other - they meet at exactly three
fields in Mongo, and one of them flows the other way:

| Field | Written by | Read by |
|-------|-----------|---------|
| `marked_for_exit` on a position | `signal` | `momentum` sells it, whatever the reason |
| `plan.target` | `signal` | `momentum` buys whatever of it is missing |
| `meta.last_rebalanced_month` | **`momentum`** | `signal` stops re-deciding the month |

That last row is the one to keep in mind: **a month counts as rebalanced when the
money moved, not when it was decided**, and only `momentum` is in a position to
say so. Until it stamps the month, `signal` re-decides the rebalance on the
freshest candles every session - which is exactly what makes a ranking computed
on a stale candle, or a morning the broker rejected every buy, self-correcting
rather than lost.

Each target entry carries everything needed to place the order -
`{symbol, secid, tsym, bucket}` - so `momentum` never reads `etf_universe` at
all. It has to come from `signal`: a name we do not hold yet has no position
document to look it up on, and `signal` has already resolved all three fields at
the moment it writes the plan.

- **`signal/`** - runs **early, before the open**, on the previous session's
  completed daily candles. Analysis only, never places an order. It does three
  things, and only the third is monthly:
  - **every session** - update each holding's trailing peak and flag stop
    breaches (`marked_for_exit`, `exit_reason: trailing_stop`), and remove the
    stopped name from the target. A stop can break on any session, so this is
    unconditional.
  - **every session** - rank the full universe and post it to Slack. The rank
    only *drives* a decision at a rebalance, but a ranking you cannot see is a
    ranking you cannot sanity-check, so the ~28 rate-limited Dhan calls a day are
    accepted deliberately. Computing it changes nothing on a non-rebalance
    session; it is written to `plan.ranking` only when a plan is written.
  - **only while this month's rebalance is still open** (`month_key()` differs
    from the `last_rebalanced_month` that **`momentum`** stamped) - flag the
    holdings that fell out of the retain band (`marked_for_exit`,
    `exit_reason: rebalance`) and write the **target** book. Once `momentum`
    reports the buying is done, the target is left alone for the rest of the
    month.

  Rotations and stops carry the **same flag** on purpose. To `momentum` an exit
  is an exit; `exit_reason` is a label for the ledger, not something it acts on.

  *(Every run asks **one** liquid name - `NIFTYBEES`, the `CALENDAR_REF`
  constant - for the newest daily bar, and stamps that date on the plan and on
  `meta.last_candle_date`. In **paper mode** it is a **record, not a gate**: the job does not stop
  when the bar is unchanged since the last run, it just says so in Slack next to
  the wall clock. Deciding whether today's bar is published yet is done by
  choosing the cron slot, by hand. Which session is "now" is a property of the
  market, not of what we happen to hold, so this works with zero holdings and on
  a month with no rebalance due. How soon after the close Dhan publishes has not
  been measured; the only observation is that the 2026-09-25 bar was absent at
  22:57 and present by 12:03 the next day, a 13-hour bracket that proves nothing
  narrower - which is why the log line is there.*

  *Re-running the job by hand is harmless, but note what that now rests on. On a
  month `momentum` has already executed, the rebalance gate stops it. On a month
  still open, a re-run **re-decides** the target - identical candles give an
  identical plan, so it is idempotent in practice, but a fresher candle will
  legitimately change it. That is the trade: the rebalance is no longer frozen
  the instant it is first decided, in exchange for being retried until it is
  actually paid for.)*
- **`momentum/`** - runs **at/just after the open**. The only job that trades:
  sell everything flagged, and if nothing sold, buy whatever the target says is
  missing. It ranks nothing and chooses nothing. The single decision it does make
  is the one above - whether this month's buying is complete - and it takes two
  conditions, both of which matter:
  - the stored plan must be for **this** month, or it would mark a month
    rebalanced that `signal` has never ranked for, silently skipping it;
  - **nothing** may still be missing from the target, so a rejected buy leaves
    the month open and the next session retries instead of skipping it.

  Once stamped, `momentum` refuses new entries until the next month. That is a
  second lock on the no-refill rule (`signal` dropping the stopped name from the
  target is the first), and it is what keeps cash freed by a mid-month stop idle
  until the next rebalance. See *Settlement* below.

Each folder is a standalone job (own `Dockerfile` + `requirements.txt` + `.env`),
exactly like the other strategies.

## Settlement: T+1 (sell today, come back tomorrow)

The broker (Dhan) runs a **strict T+1 settlement cycle** - cash freed by a
same-day **sell** is **not usable to buy** until the next session. `momentum`
handles this by not trying to be clever about it:

```
1. sell every holding flagged marked_for_exit
2. sold anything?  -> STOP. Nothing else can happen today.
3. otherwise       -> buy whatever of plan.target we are not already holding
```

The job never remembers what to buy tomorrow, because **the target is not a
shopping list - it is the book we should end up holding**. Tomorrow it compares
the holdings against the target again and the missing names are still missing.
That one property is what makes the whole thing work:

- **a completed, fully persisted run can be repeated** - the recorded holdings
  determine what is still missing; unresolved executions block restart;
- **a missed `momentum` run** is simply picked up by the next session;
- **a missed `signal` run** leaves the target as it was, so nothing unexpected
  is bought;
- **confirmed zero-fill rejections can retry next session.** A rejected *sell*
  stays flagged and a rejected *buy* leaves the name missing. Ambiguous submissions,
  partial fills and persistence failures instead require manual reconciliation.

So a rebalance that sells splits naturally across two sessions:

- **Day 1** - `signal` has flagged the rotations; `momentum` sells them and stops.
- **Day 2** - nothing is flagged, so nothing sells, and the names still missing
  from the target are bought with the now-settled cash. This matches the
  `entry_lag=1` backtest.

**The target is not frozen between those two days.** `momentum` has not stamped
the month yet (nothing was bought on day 1), so day 2's `signal` run re-decides
the rebalance on day 2's candle - and if the ranking has moved, the names bought
may differ from the ones day 1 sold for. This is a real, accepted consequence of
letting `momentum` own the month: the alternative was freezing the plan the
instant it was decided, which also froze a plan decided on a stale candle or a
morning every order was rejected. Retrying until the money actually moves was
judged worth one day of drift at the seam.

Two cases fall out of that ordering rather than needing their own code:

- **A rebalance that sells nothing** (the very first run, or a month whose
  holdings were all retained) skips step 2 and buys the **same day**.
- **A mid-month trailing stop** sells and stops, and buys nothing back - because
  `signal` removed the stopped name from the target when it flagged it. That one
  line *is* the no-refill-on-stop rule; leave it out and the next session would
  buy the name straight back.

Deferring (only when something was sold) costs roughly **~1.8 CAGR points** vs a
hypothetical fully same-day rotation - the freed sale cash sits idle one extra day
and a next-session entry buys slightly higher. It is a one-time step per rotation,
not a per-day bleed; buys funded by already-settled cash (first run / idle
redeploys) are **not** delayed.

## MongoDB schema (`Bots` database)

### Charge accounting (local update, 2026-10-26)

The momentum job requires `tamingnifty==2.3.2`; publish that library version and
rebuild the job before deploying this change. The signal job is unchanged.

Position documents add only `charges` and `net_pnl`; `pnl` and `roi` remain
gross. While active, `charges` contains incurred entry charges and `net_pnl` is
null. On close, `charges` becomes the complete entry/exit breakdown and
`net_pnl = pnl - charges.total`. Top-ups accumulate actual entry-order fees
without creating duplicate positions. Gross sale P&L uses proceeds minus the
stored deployed capital, avoiding rounding drift from the displayed weighted
entry price.

The accounts cache keeps gross `total_pnl`, adds realized `net_pnl` and itemized
incurred `charges`, and uses net results for win/loss counts. Its balance and
available cash deduct **closed round-trip costs plus active entry costs exactly
once**. Buy quantities reserve estimated entry fees within each quoted budget;
actual market fills can still move after sizing. Rankings, monthly rebalance,
T+1, trailing-stop basis and no-refill rules are unchanged. Balance is still
realized-only: it does not include open MTM, and `shadow_pnl` remains gross.

ETF delivery STT is 0.001% on domestic equity ETF sells and zero on buys;
GOLDIETF, LIQUIDCASE and LTGILTBEES are exempt. The owner approved provisional
DP of Rs12.50 plus GST for a full-position delivery sale (one symbol/day).
MON100, HNGSNGBEES, SILVERBEES and any unregistered ETF are blocked from new
buys with a notification until tax treatment is verified. See the vault's
`Trading Charges - Arrow and Dhan Reference` for sources and limitations.

Legacy positions without `charges` are reconstructed from their stored capital
and exit proceeds for account calculations; they are not silently assumed
cost-free. No historical momentum Mongo records were backfilled in this change.
Legacy estimates cannot recover per-order rounding for unrecorded top-ups.

Run `python test_net_pnl.py` for focused accounting, fee-reserve and blocked-ETF
tests without connecting to broker, Mongo or Slack.

Shared, read by both jobs (seeded once; already populated in prod):

| Collection | `_id` | Contents |
|------------|-------|----------|
| `etf_universe` | symbol | `{symbol, tsym, secid, bucket, name, is_park}` - 27 ETFs + `LIQUIDCASE` |

Read by `signal` only. `momentum` reads no shared collection - everything it
needs to place an order reaches it on a position document or a target entry. The strategy parameters are constants
in the job files (see *The strategy* above), so there is nothing else to seed.

Per-user ledger (`<user>` = `user_name` env; created lazily by `momentum`):

| Collection | Docs |
|------------|------|
| `etf_positions_<user>` | one doc per position, and **nothing else** |
| `etf_state_<user>` | the three control singletons - `_id:accounts` (the ledger), `_id:meta` (`last_candle_date` written by `signal`, `last_rebalanced_month` written by **`momentum`**), `_id:plan` (four fields, see below) |
| `etf_orders_<user>` | one doc per placed/simulated order |

`_id:plan` is deliberately four fields and nothing more:

| Field | What it is |
|-------|-----------|
| `for_month` | the month this rebalance is for, e.g. `2026-10` |
| `signal_date` | the daily candle it was decided on |
| `target` | the book `momentum` reconciles towards - `{symbol, secid, tsym, bucket}` per name |
| `ranking` | every eligible ETF that session: `{symbol, rank, momentum}` |

`target` is the only field `momentum` reads. What was retained, what rotated out
and what got stopped is **not** stored here, because the position documents
already record it (`entry_date`, `status`, `exit_reason`) - a copy in the plan
would only go stale the moment a mid-month stop edits `target`. `ranking` stays
because it is the one thing the positions cannot tell you after the fact: why
these four names and not the others. Same reasoning as `_id:accounts` being
derived rather than kept by hand.

The control docs used to share the positions collection, which worked only because
they had no `status` field and so fell out of `find({"status": "active"})`. That is
a trap now that the ledger is **derived** from exactly those queries - one stray
`status` field on a singleton would silently skew the P&L - so they live apart.

`_id:accounts` is a **cache**: `momentum` recomputes it from the position documents
after every buy and sell (`compute_accounts`), so it self-heals and can never drift.
Read it, don't write it.

## Implementation notes

Small operational facts that the code assumes. They live here rather than as
comments so the jobs stay short enough to read in one screen.

**Dhan rate-limits the data API.** Walking all 28 ETFs back to back with no pause
gets most calls refused with `DH-904`; measured 2026-09-25, **17 of 27 failed at
no sleep and 0 failed at 0.25s**. `PAUSE_BETWEEN_CALLS = 0.5` in
`momentum_signal.py` waits before every candle request - at half a second the
whole universe still finishes in under 20 seconds. That budget is what makes a
**daily** ranking affordable: ~29 calls every session, ~20 seconds, deliberately
paid so the order book is visible every day rather than once a month.

**A partial universe only aborts the job when a plan was going to be written.**
If Dhan answers for fewer than 80% of the candidates, `signal` refuses to write a
rebalance plan from it and exits 1 - a half-empty universe would rank the wrong
names to the top. On a month that is already executed there is no plan to write,
so a rate-limited session logs the warning and finishes normally rather than
exiting non-zero every day.

**`signal` fetches in stages and never fetches the same name twice** - the
calendar reference first, then the holdings, then the rest of the universe, each
stage skipping what an earlier one already pulled. A holding that has dropped out
of `etf_universe` carries its own `secid` on the position document, so its stop
keeps being maintained.

**`secid` is the NSE exchange token, which is also Dhan's `securityId`** for cash
equity - the universe needed no change for the broker move. Dhan keys orders and
quotes by `securityId`, not by trading symbol; the `tsym` is carried alongside
purely so Slack messages and Mongo docs are readable. Every `secid` reaches
`momentum` already resolved - on the position document for a sell, on the target
entry for a buy - so the job that places orders never looks one up.

**Dhan only accepts orders from a whitelisted static IP.** `momentum` prints the
address the container actually egresses on at every run - that is the first thing
to check when orders start getting refused.

**Only confirmed zero-fill terminal failures are safe to retry.** Placement
exceptions (including HTTP errors/timeouts) now propagate into the durable
fail-stop guard, because acceptance may be unknown. Pending/partial or inconsistent
fills also stop. Explicit rejected/cancelled/expired orders with `filledQty=0`
retain the next-session retry behavior. Terminal success is `TRADED`, not `COMPLETE`.

**The strategy parameters are constants, not config.** They used to sit in an
`etf_params` document in Mongo, which meant the strategy could be changed without
a code change and without leaving a trace. As constants, git history is the audit
trail and changing one costs a commit and a redeploy - the right amount of
friction for numbers that define the strategy. The universe stays in Mongo
because it is data, and it is edited far more often.

## Layout

```
momentum-investing/
|-- signal/
|   |-- momentum_signal.py   # ALL decisions: stops + ranking daily, rotations + target while the month is open. No orders.
|   |-- requirements.txt     # all deps (incl. tamingnifty==2.4.7)
|   |-- Dockerfile           # COPY . ; pip install -r src/requirements.txt
|   `-- .env                 # secrets (gitignored)
|-- momentum/
|   |-- momentum.py          # sell what is flagged, buy what the target lacks, close the month (DRY-RUN unless live_trading=true)
|   |-- requirements.txt
|   |-- Dockerfile
|   `-- .env                 # secrets (gitignored)
`-- .github/workflows/       # CI/CD: build per-folder images, deploy 2 jobs
```

All job dependencies are installed **from `requirements.txt` inside the
Dockerfile** - no ad-hoc `pip install`, matching the other strategies. The
strategy parameters are constants at the top of each job file (no `config.py` in
the repo); the ETF universe lives in Mongo - edit it directly in the `Bots` DB.

## Running

```bash
# SIGNAL - early morning (writes peaks, stop flags, and the rebalance plan)
docker build -t etf-signal ./signal
docker run --rm --env-file signal/.env etf-signal

# MOMENTUM - at/just after the open (DRY RUN while live_trading=false)
docker build -t etf-momentum ./momentum
docker run --rm --env-file momentum/.env etf-momentum
```

In production these are cron-scheduled Azure Container App Jobs (see the CI/CD
workflow): `signal` early in the morning, `momentum` shortly after the open.
`signal` **must** finish before `momentum` starts - `momentum` acts on
the target and the exit flags that `signal` writes, and decides nothing itself.

Both jobs require `tamingnifty==2.4.7` and the annual `NSE:YYYY` document
in `Bots.exchange_calendars`. Startup checks the IST trading date before broker
login, market data, state writes or polling, in dry-run and live modes. Holidays
and weekends exit successfully; missing/invalid calendars or DB failures abort
nonzero (fail-closed). Seed and verify the current year's calendar before starting;
cron alone does not establish a regular NSE session.
Offline startup checks: `python test_startup_calendar.py`.

## Safety

The executor checks `Bots.execution_guards` at startup before login. Each whole
buy/sell operation (including order, position and accounts persistence) reserves
scope `<MONGO_DB>.etf_positions_<ledger_user>` before execution. Ambiguous submissions,
partial/unknown fills and unconfirmed writes stop nonzero with a durable pending/
failed latch; paper mode uses the same protection. No automatic retry or restart
clearance occurs. Reconcile broker orders/fills/holdings and Mongo records first,
then manually clear only that scope's guard. Never clear a guard just to restart.
An unresolved latch also prevents exits; arrange manual position management.
Keep one executor per account: this latch is not exactly-once order deduplication
or automatic broker-position reconciliation.
Offline checks: `python -m unittest test_startup_calendar test_live_preparation`,
`python test_execution_safety.py` and `python test_net_pnl.py`.
CI runs these before building/deploying, checks image imports and refuses a
deployment while either job is running; it never stops/restarts an execution.
Both build contexts exclude `.env` files and Python caches.

- **`live_trading=false` (default) = DRY RUN.** `momentum` simulates fills at LTP,
  updates the Mongo ledger, and sends nothing to the broker. Set
  `live_trading=true` only after explicit go-live sign-off. Same flag name and
  same true/false values as the other strategies.
- **100-trade rule.** The forward-test requirement remains unmet. The owner
  explicitly approved this strategy's exception on November 24, 2026;
  this is not a general relaxation or a claim of a validated edge.
- **Concentration.** See the runaway-winner caveat above - size total capital with
  the understanding that a single ETF can dominate the book.

## Validation status

- **Decision logic** is proven equivalent to the validated engine: the ranking +
  trailing-stop math in `signal/momentum_signal.py` matches the reference engine
  across 144,000 randomized checks (0 mismatches), and the earlier offline test
  matched `bt_v2.py` on 37/37 monthly rebalances and every stop breach date.
  **Re-proved 2026-09-27 after the ranking went daily and the month moved to
  `momentum`**: a 750-session replay over the live 27-ETF universe still gives
  37/37 identical rankings, 37/37 identical selections and 750/750 identical stop
  sessions - **0 mismatches**. Neither change touches what the strategy decides;
  they change *when* it is computed and *who* records that it was paid for.
- **T+1 settlement (exit-d1 / enter-d2)** is validated end-to-end: a 3-year
  day-by-day replay drives the **real** `signal` + `momentum` modules (over a fake
  Mongo + mock broker) and compares to the `entry_lag=1` backtest. Every rebalance
  correctly defers its buys (no buy ever lands on a session that sold something)
  and places them the next session. *(That replay predates the 2026-09-26 rework, which moved every decision into
  `signal` and left `momentum` reconciling holdings against `plan.target`; the
  same day-1/day-2 split is now produced by the sell-then-stop ordering instead,
  and is covered by a 27-check branch test on `momentum`, a 26-check test that
  `signal` really does make every decision - including that a stop removes its
  name from the target, which is the no-refill rule - and a 27-check test that
  `momentum` closes the month only once the buying has actually completed.)* The
  port reproduces the engine's rebalance decisions except for a handful of
  marginal whole-unit buys over 3 years (benign, +2.25% on the ledger). T+1 costs
  ~3 CAGR points vs same-day (engine 55.9% vs 58.9%).
  *(That replay ran with a 5 bps sizing buffer that has since been removed, so
  whole-unit rounding is now the only source of divergence. Removing the buffer
  can only raise a buy by `alloc x 0.0005 / price` units — under 1 unit for any
  ETF above ~Rs50 at a ~Rs1L slice — so the conclusion stands, but the +2.25%
  figure itself has not been re-measured.)*
- **Symbols**: all 28 stored `secid` values are NSE exchange tokens, verified
  against Dhan's NSE cash scrip master on 2026-09-25 — every one matches Dhan's
  `SECURITY_ID` exactly (0 mismatch, 0 missing), so the universe needed no
  change for the broker move.
- **Not** yet validated: live broker fills, slippage, real-world execution.
  Offline mocks and dry-run fills do not validate these.
