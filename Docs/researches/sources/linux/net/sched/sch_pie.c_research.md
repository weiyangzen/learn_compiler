# Research: sources/linux/net/sched/sch_pie.c

## Purpose

`sch_pie.c` implements the PIE active queue management qdisc, using a proportional-integral controller to adjust drop/mark probability based on queue delay.

## Important APIs/Data Structures

- `struct pie_sched_data` contains PIE variables, parameters, stats, the adaptation timer, and the owning qdisc pointer.
- Exported algorithm helpers are `pie_drop_early()`, `pie_process_dequeue()`, and `pie_calculate_probability()`.
- Netlink policy accepts target delay, packet limit, update interval, alpha, beta, ECN, bytemode, and dequeue-rate estimator toggles.
- Qdisc callbacks are `pie_qdisc_enqueue()`, `pie_qdisc_dequeue()`, `pie_change()`, `pie_init()`, `pie_reset()`, `pie_destroy()`, `pie_dump()`, and `pie_dump_stats()`.

## Control Flow

Initialization fills default PIE parameters and variables, initializes the adaptation timer, applies optional user configuration, and starts the timer.

Enqueue enforces hard packet limit, calls `pie_drop_early()` using current backlog and packet size, optionally ECN-marks instead of dropping when probability is low enough, stores enqueue timestamps when the dequeue-rate estimator is disabled, updates stats, and appends accepted packets to the qdisc tail.

Dequeue removes the head packet and calls `pie_process_dequeue()` to update measured delay or dequeue-rate estimate and reduce burst allowance. The timer periodically calls `pie_calculate_probability()` under the qdisc root lock to update `vars->prob` from current delay, target delay, old delay, alpha, beta, and nonlinear protections.

Configuration updates parameters under tree lock and drops excess packets if the new limit is below current queue length.

## Dependencies

- PIE core definitions from `<net/pie.h>`.
- Qdisc queue helpers, timers, random bytes, ECN marking, psched time conversion, and gnet stats.
- Exported helper functions are available to other PIE-derived schedulers.

## Integration Points

- Registers qdisc id `pie`.
- Dumps standard `tc_pie_xstats` with probability, delay, queue, drop, ECN mark, and dequeue-rate state.
- Timer-based control loop integrates with the qdisc root lock and `qdisc_root_sleeping()`.

## Risks

- Probability arithmetic uses scaled integer math; overflow/underflow guards are essential to keep `vars->prob` bounded.
- `dq_rate_estimator` changes the meaning of delay measurement; timestamp and rate-estimator paths must not be mixed accidentally.
- Timer deletion must be synchronous during destroy to avoid accessing freed qdisc-private data.
- ECN marking is limited to probability at or below 10%; above that threshold packets are dropped.

## Test/Build Signals

- Build should export the three PIE helper symbols for other modules.
- Functional tests can drive queue growth and observe early drops, ECN marks, and probability changes in `tc -s qdisc`.
- Reconfiguration tests should shrink `limit` and confirm backlog reduction.
- Timer tests should verify probability updates stop after qdisc destroy/reset.
