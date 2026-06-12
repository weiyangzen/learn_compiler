# Research: sources/linux/tools/perf/bench/futex-wake-parallel.c

## Purpose
This file benchmarks parallel futex wake latency by blocking many waiters on one futex and using multiple waking threads to wake equal shares concurrently.

## Important APIs/Data Structures
- `bench_futex_wake_parallel()` is the entry point when `HAVE_PTHREAD_BARRIER` exists; otherwise a stub reports the test disabled.
- `struct thread_data` records each waking thread, number of wakeups, and runtime.
- `blocked_worker` stores waiter pthreads.
- `pthread_barrier_t barrier` synchronizes waking threads and the main thread.
- `params.nwakes` is the number of waking threads; local `nwakes` is wakeups per waking thread.

## Control Flow
The full implementation parses options, validates that waking threads divide blocked threads evenly, creates blocked worker threads behind a mutex/cond barrier, waits briefly for them to block in `futex_wait`, then creates waking workers. Wakers synchronize on a pthread barrier and each calls `futex_wake(&futex, nwakes, futex_flag)` while measuring per-thread runtime. The main thread joins waiters and wakers, updates per-run and aggregate stats, and prints average per-waker latency plus futex bucket state. A SIGINT handler stops further repeats.

## Dependencies
The file depends on pthread barriers, pthreads, perf mutex/cond/stat helpers, perf CPU maps, futex wrappers, futex bucket helpers, parse-options, signals, mlockall, and debug output for the stub.

## Integration Points
`bench_futex_wake_parallel()` is declared in `bench.h` and belongs to the futex benchmark group. It uses the same `bench_futex_parameters` fields as other futex benchmarks.

## Risks
Without pthread barrier support the benchmark compiles as a no-op stub. The workload requires `params.nthreads % params.nwakes == 0`; otherwise it aborts. The fixed sleep before waking is a heuristic for wait-state readiness. Parallel wake contention intentionally depends on scheduler placement and hash-bucket behavior.

## Test/Build Signals
Build signals include both stub and full paths depending on `HAVE_PTHREAD_BARRIER`. Runtime signals include successful default CPU-count runs, correct divisibility errors, and aggregate per-thread latency output for `--nwakers`, `--threads`, `--shared`, and bucket options.
