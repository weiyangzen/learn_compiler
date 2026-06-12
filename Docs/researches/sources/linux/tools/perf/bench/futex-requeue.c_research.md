# Research: sources/linux/tools/perf/bench/futex-requeue.c

## Purpose
This file benchmarks futex requeue latency by blocking threads on one futex and requeueing them to another, optionally using PI-aware requeue operations.

## Important APIs/Data Structures
- `bench_futex_requeue()` is the entry point.
- `futex1` is the source futex and `futex2` is the target futex.
- `params.nrequeue`, `params.broadcast`, and `params.pi` control requeue batch size and operation family.
- `block_threads()` creates CPU-affined worker threads and starts them behind a barrier.
- `workerfn()` waits through `futex_wait()` or `futex_wait_requeue_pi()`.

## Control Flow
The entry point parses options, creates an online CPU map, installs a SIGINT handler, optionally locks memory, defaults thread count to CPU count, caps or broadcasts the requeue batch size, applies private/shared flags and bucket settings, and initializes stats/barriers. Each repeat creates and releases worker threads into the wait path, sleeps briefly to let them block, then times a loop of `futex_cmp_requeue()` or `futex_cmp_requeue_pi()` until all threads are moved. Non-PI mode wakes all requeued waiters from `futex2`; PI mode accounts for the mandatory first wakeup. Runs are joined, stats are updated, and a summary is printed.

## Dependencies
The file uses pthreads, perf CPU maps, perf mutex/cond/stat helpers, futex wrappers, futex bucket helpers, parse-options, time constants, mlockall, and signals.

## Integration Points
`bench_futex_requeue()` is declared in `bench.h` and lives in the perf bench futex command family. It shares the futex parameter structure with other futex benchmarks.

## Risks
The benchmark assumes a short `usleep(100000)` is sufficient for all workers to enter the kernel wait state. PI and non-PI requeue semantics differ, so output adjusts counts but direct comparison needs care. The global `done` only stops repeat scheduling, not workers already in a wait path. Kernel support for PI requeue operations is required for `--pi`.

## Test/Build Signals
Build requires futex requeue constants, pthreads, and perf utility support. Runtime signals include per-run requeue timing, final average requeued count/time, correct behavior with `--broadcast`, `--pi`, `--shared`, and futex bucket options.
