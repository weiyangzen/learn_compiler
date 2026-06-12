# Research: sources/linux/kernel/sched/pelt.c

## Purpose

This file implements Per Entity Load Tracking (PELT), the exponentially decayed load, runnable, and utilization accounting used by CFS entities, CFS runqueues, RT/DL runqueues, IRQ time, and hardware pressure. It provides the math that turns recent runnable/running time into scheduler capacity signals.

## Important APIs/Data Structures

- `decay_load()` computes `val * y^n` using `runnable_avg_yN_inv[]`, with `y^32 ~= 0.5`.
- `accumulate_sum()` advances `sched_avg` sums across 1024 ns units and 1024 us PELT periods.
- `___update_load_sum()` updates `load_sum`, `runnable_sum`, `util_sum`, `period_contrib`, and `last_update_time`.
- `___update_load_avg()` derives `load_avg`, `runnable_avg`, and `util_avg` using `get_pelt_divider()`.
- `__update_load_avg_blocked_se()`, `__update_load_avg_se()`, and `__update_load_avg_cfs_rq()` update CFS entity and runqueue averages.
- `update_rt_rq_load_avg()` and `update_dl_rq_load_avg()` account binary running time for RT and DL runqueues.
- `update_hw_load_avg()` accounts hardware pressure when `CONFIG_SCHED_HW_PRESSURE` is enabled.
- `update_irq_load_avg()` accounts IRQ execution when `CONFIG_HAVE_SCHED_AVG_IRQ` is enabled.
- `update_other_load_avgs()` updates all non-fair class averages for a locked runqueue.

## Control Flow

Each update computes elapsed time from `sched_avg.last_update_time`, discards negative deltas caused by clock initialization transitions, and ignores sub-unit deltas. It converts nanoseconds to 1024 ns units, updates `last_update_time`, clears runnable/running inputs when load is zero, and calls `accumulate_sum()`.

`accumulate_sum()` combines partial old periods, full periods, and the current partial period. When a PELT period boundary is crossed, old sums are decayed and new contributions are accumulated. `___update_load_avg()` then divides by the period-aware divider so averages do not oscillate near segment boundaries.

Entity-specific wrappers supply the right load/runnable/running signals: CFS tasks use `se->on_rq`, `se_runnable()`, and `cfs_rq->curr == se`; CFS runqueues use scaled load weight, hierarchical runnable count, and current entity state; RT/DL use binary running; hardware pressure uses capacity delta as a weighted signal; IRQ accounting decays normal time first and then adds IRQ running time pessimistically near the update point.

## Dependencies

The file includes `pelt.h`, which brings in `sched.h` and generated constants from `sched-pelt.h`. It depends on `struct sched_avg`, `struct sched_entity`, `struct cfs_rq`, `struct rq`, scheduler class symbols, architecture capacity and frequency scaling, tracepoints, and feature helpers such as utilization-estimation updates.

## Integration Points

Fair scheduling calls the CFS entity and runqueue update functions before consuming load/utilization. RT and DL scheduling call their runqueue update helpers from class callbacks and ticks. `update_other_load_avgs()` is a shared runqueue-level hook for non-CFS utilization signals. `pelt.h` supplies clock scaling and divider helpers used by these functions and by idle transitions.

## Risks

The math depends on fixed-point decay constants and period accounting; off-by-one errors in `period_contrib` or divider calculation change utilization signals globally. Clock regressions are tolerated only by resetting update time. Capacity invariance depends on callers passing the appropriate PELT clock or task clock. IRQ accounting cannot know the exact interrupt timing and intentionally assumes a pessimistic placement. The `UTIL_AVG_UNCHANGED` flag must be cleared when `util_avg` changes or utilization estimation users can see stale state.

## Test/Build Signals

Build signals include `CONFIG_SCHED_HW_PRESSURE` and `CONFIG_HAVE_SCHED_AVG_IRQ`. Runtime validation includes scheduler tracepoints for PELT updates, cpufreq utilization response, CFS group scheduling behavior, RT/DL utilization tracking, IRQ-heavy workloads, asymmetric CPU capacity tests, and checking that no negative or overflowing averages appear after idle, migration, or clock-source transitions.
