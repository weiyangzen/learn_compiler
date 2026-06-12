# Research: sources/linux/kernel/sched/loadavg.c

## Purpose

This file computes the global Unix load averages (`avenrun[3]`) while avoiding expensive global scans on large systems and accounting for tickless (`NO_HZ`) CPUs. The load signal is an exponentially decaying average of runnable plus uninterruptible tasks.

## Important APIs/Data Structures

- `atomic_long_t calc_load_tasks` holds the globally folded active task count.
- `unsigned long calc_load_update` is the next global sampling deadline.
- `unsigned long avenrun[3]` stores the 1, 5, and 15 minute fixed-point load averages.
- `get_avenrun()` copies load averages to callers with caller-provided offset/shift.
- `calc_load_fold_active()` folds one runqueue's `nr_running + nr_uninterruptible` delta into a per-rq baseline.
- `calc_load_n()` applies decay for multiple missed sample periods.
- Under `CONFIG_NO_HZ_COMMON`, `calc_load_nohz[2]` and `calc_load_idx` track folded deltas from tickless CPUs.
- `calc_global_load()` updates the global averages.
- `calc_global_load_tick()` is called from scheduler tick to fold per-CPU deltas.

## Control Flow

Each runqueue keeps `calc_load_active` and `calc_load_update`. On scheduler ticks, `calc_global_load_tick()` checks whether the local update window has arrived, calls `calc_load_fold_active()`, adds nonzero deltas to `calc_load_tasks`, and advances the local deadline by `LOAD_FREQ`.

The global timer calls `calc_global_load()` after a grace period of ten ticks beyond `calc_load_update`, allowing CPUs time to fold their deltas asynchronously. It folds old nohz deltas, converts active tasks to fixed-point, updates the three `avenrun` values with `calc_load()`, advances the global deadline, and calls `calc_global_nohz()` to catch up if nohz caused multiple missed load intervals.

For nohz CPUs, `calc_load_nohz_start()` folds pending local deltas into a double-buffered nohz accumulator on entry to nohz. `calc_load_nohz_stop()` skips local samples that were already represented by nohz accounting. `calc_load_nohz_remote()` supports remote folding for nohz_full tracking. The read/write index offset separates old-window nohz deltas from new-window deltas.

## Dependencies

The file includes `linux/sched/nohz.h` and `sched.h`. It depends on fixed-point load helpers and constants such as `LOAD_FREQ`, `FIXED_1`, `FSHIFT`, `EXP_1`, `EXP_5`, and `EXP_15` from scheduler headers. It uses jiffies time comparisons, atomic longs, and memory barriers to coordinate asynchronous nohz folding.

## Integration Points

Scheduler tick code calls `calc_global_load_tick()` per CPU. Global timer code calls `calc_global_load()`. NO_HZ entry/exit paths call `calc_load_nohz_start()` and `calc_load_nohz_stop()`, with nohz_full support using `calc_load_nohz_remote()`. External load readers use exported `avenrun` or `get_avenrun()`.

## Risks

The algorithm deliberately tolerates asynchronous per-CPU folding, but late CPUs can distort a sample. The ten-tick grace period is an assumption about worst-case IRQ-off latency. `nr_uninterruptible` is only accurate as a global sum, so per-CPU interpretation is unsafe. NO_HZ index flipping relies on memory barrier pairing; incorrect ordering can double-count or miss tickless deltas. Negative active counts are clamped to zero before load calculation.

## Test/Build Signals

Build signals include `CONFIG_NO_HZ_COMMON` enabled and disabled. Runtime validation includes comparing `/proc/loadavg` behavior under CPU-bound, sleeping, and uninterruptible workloads; testing nohz idle and nohz_full CPUs; checking that load catches up after long tickless intervals; and ensuring no regressions on large CPU-count systems where global scanning would be too expensive.
