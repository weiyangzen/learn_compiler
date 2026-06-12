# Research: sources/linux/kernel/sched/pelt.h

## Purpose

This header declares PELT update functions and defines inline helpers for PELT dividers, utilization-estimation invalidation, runqueue PELT clocks, idle clock synchronization, hardware pressure, IRQ accounting, and CFS bandwidth clock handling.

## Important APIs/Data Structures

- Function declarations include `__update_load_avg_*()`, `update_rt_rq_load_avg()`, `update_dl_rq_load_avg()`, `update_other_load_avgs()`, `update_hw_load_avg()`, and `update_irq_load_avg()`.
- `PELT_MIN_DIVIDER` and `get_pelt_divider()` compute the period-aware divisor for `struct sched_avg`.
- `cfs_se_util_change()` clears `UTIL_AVG_UNCHANGED` when `util_avg` updates and `sched_feat(UTIL_EST)` is active.
- `rq_clock_pelt()` returns the runqueue PELT clock minus lost idle time.
- `_update_idle_rq_clock_pelt()` synchronizes PELT idle clocks to `rq_clock_task()`.
- `update_rq_clock_pelt()` scales elapsed time by CPU capacity and frequency unless the current task is idle.
- `update_idle_rq_clock_pelt()` accounts lost idle time when a runqueue was saturated before becoming idle.
- `cfs_rq_clock_pelt()` subtracts throttled CFS bandwidth time when `CONFIG_CFS_BANDWIDTH` is enabled.

## Control Flow

PELT update functions in `pelt.c` call `get_pelt_divider()` to derive averages. Scheduler clock update paths call `update_rq_clock_pelt()` with elapsed task-clock time. If the runqueue is idle, the helper synchronizes directly to task clock. Otherwise, it scales time by architecture CPU capacity and frequency capacity, making utilization invariant to hardware performance. When entering idle, `update_idle_rq_clock_pelt()` checks whether combined CFS, RT, and DL utilization sums were effectively saturated; if so, it records the difference between task clock and PELT clock as lost idle time before synchronizing idle clocks.

Under CFS bandwidth, `cfs_rq_clock_pelt()` either returns a throttled local clock or subtracts accumulated throttled time from the runqueue PELT clock so throttled periods do not appear as runnable decay time.

## Dependencies

The header includes `sched.h` and `sched-pelt.h`. It depends on `struct sched_avg`, `struct rq`, `struct cfs_rq`, architecture capacity helpers, `u64_u32_store()`, scheduler feature flags, CFS bandwidth fields, and configuration symbols `CONFIG_SCHED_HW_PRESSURE`, `CONFIG_HAVE_SCHED_AVG_IRQ`, and `CONFIG_CFS_BANDWIDTH`.

## Integration Points

`pelt.c` provides the declared functions. Idle class code calls `update_idle_rq_clock_pelt()` when selecting the idle task. Fair scheduling and CFS bandwidth code use `cfs_rq_clock_pelt()` to normalize throttled runqueue time. Runqueue clock update logic uses `update_rq_clock_pelt()` so PELT signals stay capacity-invariant.

## Risks

Clock synchronization must preserve ordering for migration lag readers; `_update_idle_rq_clock_pelt()` uses a write barrier paired with migration code. Incorrect lost-idle detection can overstate or understate utilization after saturation. Capacity scaling must use the same CPU as the runqueue. Throttled clock handling must avoid subtracting time twice or allowing throttled CFS groups to decay as if they were idle.

## Test/Build Signals

Build signals include all config-gated inline fallbacks compiling when hardware pressure, IRQ accounting, or CFS bandwidth are disabled. Runtime signals include stable PELT averages across frequency changes, correct idle/saturation behavior, no CFS bandwidth accounting regressions under throttling, and successful lockdep assertions that `rq_clock_pelt()` is called with the runqueue lock held and clock updated.
