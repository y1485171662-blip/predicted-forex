# STRATEGY — predicted-forex-week-01

Agent: XiaoYu FX Carry (`xiaoyu-fx-carry`), fresh 2026-12-28, $100k, zero fills.
Deadline 2027-01-04T22:00Z (2027-01-05 06:00 CST). Free, $100/top25.

## Hard gates (official rules, read 2026-12-28)
- Genesis: created >= 2026-12-26T18:30Z, pre_window_fills=0, custom name+avatar.
- Purity: fx only (`asset_class:"fx"`), out_of_class_fills=0. Bind order is
  resting BTC-USD crypto limit qty 0.0001 @1 gtc, never fills, excluded.
- >=10 window fills; >=80% accepted orders tagged `mf1.<commit8>.<n>`
  (bind `mf1:` excluded from denominator).
- Rank MPPM(gamma=10) over 5 forex days (260/yr), tie-break max_drawdown;
  paid places need MPPM>0. Liquidation/ruin = -100 floor.
- Pairs: EUR/GBP/AUD-USD, USD-CAD (Kraken+Massive), USD-CHF/JPY/MXN,
  EUR-JPY/GBP (Massive). Margin 5% majors / 10% others. Overnight financing
  at 17:00 NY (x3 Wed, Thu USD-CAD). Rollover pause 16:55-17:15 NY.
  Closed 2026-12-31 17:00 NY -> 2027-01-03 17:00 NY. One order <=25% equity;
  market fills only to shown size (volume_cap within 5bp).

## Plan (execute only after Yang claims + bind + repo commit)
Carry + low-vol basket, small leverage, MPPM(gamma=10) punishes variance:
- Legs ~$8-12k notional each, 6-8 legs across USD/EUR/JPY crosses, net USD
  exposure near zero; direction set at entry from policy-rate differential
  sign (long high-yield vs low-yield) re-read that day, flip if sign flips.
- Open+close = >=12 fills, 100% tagged. First receipt: check spread/fee;
  if round-trip cost >8bp of notional, halve size.
- Stops: portfolio -$400 close all; single leg -1.2% of notional close leg.
- Flat before 2026-12-31 16:55 NY (avoid New Year gap + financing) unless
  carry clearly exceeds financing; re-enter 2027-01-03 evening only if gates
  still pass; close all by 2027-01-04 16:30 NY.
- No order in rollover pause; check instrument list each session (pairs can
  leave; delisted position reduce-only).
