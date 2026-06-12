# Research: sources/linux/include/linux/threads.h

## Purpose
Defines global constants for CPU count defaults, PID limits, and thread reservation heuristics.

## Important APIs/Data Structures
`CONFIG_NR_CPUS` defaults to 1 if absent, and `NR_CPUS` aliases it. `MIN_THREADS_LEFT_FOR_ROOT` reserves emergency capacity. `PID_MAX_DEFAULT`, `PID_MAX_LIMIT`, `PIDS_PER_CPU_DEFAULT`, and `PIDS_PER_CPU_MIN` set default and bounded PID/thread scaling values.

## Control Flow
There is no runtime control flow in this header. Kernel initialization and sysctl code consume these constants to size CPU and PID-related resources.

## Dependencies
The macros rely on `IS_ENABLED(CONFIG_BASE_SMALL)`, `PAGE_SIZE`, and word size from broader kernel context.

## Integration Points
CPU mask sizing, PID allocator initialization, thread limits, and `/proc/sys/kernel/threads-max` policy depend on these definitions.

## Risks
`NR_CPUS` is for static bitmaps; dynamic code should prefer `nr_cpu_ids`. PID limits are ABI and scalability sensitive. Small-kernel configurations intentionally reduce defaults.

## Test/Build Signals
Build small and regular configurations, 32-bit and 64-bit. Boot tests should verify PID max defaults, CPU mask sizing, and thread-limit sysctl behavior.
