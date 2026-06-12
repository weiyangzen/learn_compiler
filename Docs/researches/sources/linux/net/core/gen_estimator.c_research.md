# Research: sources/linux/net/core/gen_estimator.c

## Purpose
`gen_estimator.c` implements a generic EWMA rate estimator for network statistics. It periodically samples byte and packet counters, computes smoothed bits/packets-per-second style estimates, and exposes the result through RCU-protected estimator objects used by generic statistics dumping code.

## Important APIs/Data Structures
The central internal structure is `struct net_rate_estimator`. It stores the source basic stats pointer, optional per-CPU stats pointer, optional stats lock, running-state flag, EWMA and interval log values, a `seqcount_t` for lockless readers, previous byte/packet counters, averaged byte and packet rates, next timer expiry, a timer, and an RCU head.

Exported APIs are `gen_new_estimator()`, `gen_kill_estimator()`, `gen_replace_estimator()`, `gen_estimator_active()`, and `gen_estimator_read()`. Configuration comes from a netlink `struct gnet_estimator` carried in `opt`, with `interval` and `ewma_log` controlling timer period and smoothing.

## Control Flow
`gen_new_estimator()` validates the netlink option length, constrains intervals to 250 ms through 8 s, rejects invalid EWMA logs, allocates and initializes a new estimator, samples initial counters through `est_fetch_counters()`, and then swaps it into the caller's RCU pointer under the optional lock. If an old estimator exists, its timer is synchronously deleted, its current averages are copied into the replacement, and the old object is released with `kfree_rcu()`.

`est_timer()` samples current counters, computes deltas against the previous sample, scales them by the configured interval, applies EWMA adjustment to `avbps` and `avpps`, updates them under the seqcount, advances `last_bytes` and `last_packets`, and re-arms the timer. If the timer was delayed past the expected next expiry, it reschedules for `jiffies + 1`.

`gen_kill_estimator()` atomically clears the caller's pointer, shuts down the timer, and frees with RCU. `gen_estimator_read()` uses RCU plus seqcount retry to return a consistent `gnet_stats_rate_est64` sample.

## Dependencies
The implementation depends on `gnet_stats_basic_sync`, `gnet_stats_add_basic()`, netlink attributes, timers, jiffies, spinlocks, bottom-half disabling for locked updates, RCU, seqcounts, and slab allocation. It explicitly cooperates with both shared stats and per-CPU stats sources.

## Integration Points
Generic stats dumping in `gen_stats.c` reads estimators through `gen_estimator_read()`. Traffic control and other networking subsystems can attach estimator pointers to their statistics structures, configure them via netlink, and replace or remove them through the exported APIs.

## Risks
The estimator is not intended as a complete statistics collection mechanism; it is only a smoothed rate source. Counter wrap or reset can produce large deltas because subtraction is unsigned. Timer deletion and replacement must stay synchronized with RCU pointer publication. `running` and per-CPU modes must match the actual writer model or readers can see inconsistent counters. The code warns against hardirq use when stats collection requires seqcount-safe aggregation.

## Test/Build Signals
Build coverage comes through exported estimator symbols and use of timer/RCU APIs. Validation should cover invalid netlink intervals, invalid EWMA logs, create/replace/kill cycles, reads during replacement, per-CPU stats aggregation, optional lock use, and delayed timer behavior. The absence of local selftests means integration tests need to observe netlink-visible rate estimates and ensure they decay or rise as counters change.
