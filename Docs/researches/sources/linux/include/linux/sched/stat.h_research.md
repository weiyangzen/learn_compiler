# Research: sources/linux/include/linux/sched/stat.h

## Purpose
Declares scheduler and fork counters used for process counts, runnable/iowait counts, and optional scheduler statistics enablement.

## Important APIs/Data Structures
Exports `total_forks`, `nr_threads`, per-CPU `process_counts`, `nr_processes()`, `nr_running()`, `single_task_running()`, `nr_iowait()`, `nr_iowait_cpu()`, `sched_info_on()`, and `force_schedstat_enabled()` under `CONFIG_SCHEDSTATS`.

## Control Flow
Counters are maintained elsewhere by scheduler/fork code and read locklessly by users. `sched_info_on()` folds to compile-time config state.

## Dependencies
Includes percpu and kconfig helpers; depends on scheduler counter definitions and optional schedstats config.

## Integration Points
Used by `/proc`, sysinfo, drivers, and diagnostics needing approximate process/runnable/iowait counts.

## Risks
The header documents that values are read without locking and only reliable in narrow circumstances. Consumers must tolerate races and approximate snapshots.

## Test/Build Signals
Build with SCHED_INFO/SCHEDSTATS combinations. Runtime signals include proc/stat consistency checks and scheduler stats force-enable behavior.
