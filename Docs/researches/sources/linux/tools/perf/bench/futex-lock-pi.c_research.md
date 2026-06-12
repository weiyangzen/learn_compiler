# Research: sources/linux/tools/perf/bench/futex-lock-pi.c

## Purpose
This file benchmarks priority-inheritance futex lock/unlock throughput under configurable thread counts and either shared or per-thread futexes.

## Important APIs/Data Structures
- `bench_futex_lock_pi()` is the entry point.
- `struct worker` stores thread id, futex pointer, pthread handle, and operation count.
- `global_futex` is used when all workers contend on one PI futex.
- `params.multi` switches workers to separate futex allocations.
- `workerfn()` repeatedly calls `futex_lock_pi()`, sleeps briefly, then calls `futex_unlock_pi()`.

## Control Flow
The entry point parses options, creates an online CPU map, installs a SIGINT handler, optionally locks memory, defaults thread count to CPU count, allocates worker state, chooses private/shared futex flags, applies requested futex hash bucket configuration, and starts CPU-affined worker threads behind a condition barrier. Workers loop until `done`, counting successful lock/unlock pairs. After the runtime, the main thread toggles `done`, joins workers, aggregates operations/sec, frees per-thread futexes in multi mode, and prints average throughput and bucket mode.

## Dependencies
The benchmark depends on pthreads, perf CPU maps, perf mutex/cond/stat utilities, futex PI wrappers from `futex.h`, futex bucket helpers from `futex.c`, parse-options, mlockall, and signal handling.

## Integration Points
`bench_futex_lock_pi()` is declared in `bench.h` and is part of the futex benchmark group. It uses shared bench timing globals and futex parameter conventions.

## Risks
A one-microsecond sleep inside the critical section shapes contention and is part of the measured workload. The global `done` flag is not atomic. In shared-futex mode all workers contend on `global_futex`, while multi mode removes that contention, so results are not comparable without noting the option. PI futex support and permissions vary by kernel.

## Test/Build Signals
Build requires futex PI constants and pthread support. Runtime signals include successful runs for default, `--multi`, `--shared`, and bucket options, with per-thread ops/sec and aggregate stats. Kernel errors from PI operations should produce warnings unless silent mode is used.
