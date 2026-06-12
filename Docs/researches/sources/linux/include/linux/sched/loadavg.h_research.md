# Research: sources/linux/include/linux/sched/loadavg.h

## Purpose
Defines fixed-point load-average constants and helpers for global load average calculation.

## Important APIs/Data Structures
Exports `avenrun[]`, `get_avenrun()`, `calc_load()`, `calc_load_n()`, `calc_global_load()`, and macros `FSHIFT`, `FIXED_1`, `LOAD_FREQ`, `EXP_1`, `EXP_5`, `EXP_15`, `LOAD_INT()`, and `LOAD_FRAC()`.

## Control Flow
`calc_load()` applies exponential decay: previous load times decay factor plus active count times the inverse factor, rounded upward when active load grows. `calc_load_n()` handles multiple missed intervals. Global load is updated around five-second intervals.

## Dependencies
Relies on `HZ` and fixed-point arithmetic conventions used by scheduler load tracking.

## Integration Points
Used by scheduler load accounting and proc/sysinfo paths that expose 1, 5, and 15 minute load averages.

## Risks
Changing constants affects user-visible load averages. Lower update intervals require more precision or rounding errors increase, as noted by the header.

## Test/Build Signals
Build coverage plus runtime checks comparing `/proc/loadavg` evolution under idle, CPU-bound, and nohz workloads.
