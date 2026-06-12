# Research: sources/linux/kernel/latencytop.c

## Purpose
`latencytop.c` implements scheduler latency accounting for the LatencyTOP userspace tool. It records sleep latency causes as stack traces in global and per-task fixed-size tables and exposes global data through procfs.

## Important APIs and Data Structures
- Global enable flag: `int latencytop_enabled`.
- Main accounting API: `__account_scheduler_latency(struct task_struct *tsk, int usecs, int inter)`.
- Cleanup APIs: `clear_tsk_latency_tracing()` and internal `clear_global_latency_tracing()`.
- Data storage: global `latency_record[MAXLR]` plus per-task `tsk->latency_record` and `tsk->latency_record_count`.
- Synchronization: `raw_spinlock_t latency_lock`.

## Control Flow
The sysctl handler updates `latencytop_enabled` and forces scheduler statistics when enabled. Scheduler accounting calls `__account_scheduler_latency()`, which filters long interruptible waits, zero/negative values, captures a stack trace, then updates matching global and per-task records or appends new entries until fixed tables are full.

Procfs initialization creates `/proc/latency_stats`. Reads print the version and global records as count, total latency, max latency, and symbolized backtrace. Writes clear global latency state.

## Dependencies
The file depends on scheduler latency/stat hooks, stacktrace capture, kallsyms formatting, procfs/seq_file, sysctl, and task latency fields from scheduler structures.

## Integration Points
- Scheduler code calls `__account_scheduler_latency()` when latencytop tracking is active.
- Userspace LatencyTOP reads `/proc/latency_stats`; per-task data is referenced by the documented `/proc/<pid>/latency` path outside this file.
- Sysctl `kernel/latencytop` enables the feature and scheduler stats collection.

## Risks
- Fixed-size tables drop new causes when full until userspace clears them.
- Stack traces are symbolized through `%ps`; address visibility and symbol resolution depend on kallsyms policy.
- Raw spinlock protects both global and per-task latency data, so accounting overhead matters in scheduler paths.

## Test/Build Signals
- Build with `CONFIG_LATENCYTOP`, `CONFIG_SCHEDSTATS`, procfs, and sysctl combinations.
- Runtime validation should enable `/proc/sys/kernel/latencytop`, trigger sleeps, read `/proc/latency_stats`, and write the file to clear global records.
- Tests should cover filtering of long interruptible sleeps and per-task clear behavior.
