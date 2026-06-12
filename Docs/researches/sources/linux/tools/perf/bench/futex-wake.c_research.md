# Research: sources/linux/tools/perf/bench/futex-wake.c

## Purpose
This file benchmarks futex wake latency by blocking a group of threads on a single futex and waking them in configurable batches.

## Important APIs/Data Structures
- `bench_futex_wake()` is the entry point.
- `futex1` is the shared futex all workers wait on.
- `worker` stores pthread handles for blocked waiters.
- `params.nwakes` controls the batch size for each `futex_wake()` call.
- `waketime_stats` and `wakeup_stats` aggregate latency and wake count.

## Control Flow
The entry point parses options, sets SIGINT handling, creates an online CPU map, optionally locks memory, defaults thread count to CPU count, allocates worker handles, selects private/shared futex mode, initializes barriers and stats, then repeats until `bench_repeat` or interruption. Each run creates CPU-affined waiters, releases them into `futex_wait`, sleeps briefly, times a loop of `futex_wake()` calls until all threads are woken, records stats, joins workers, and prints per-run output unless silent. Cleanup destroys synchronization primitives and prints the final average.

## Dependencies
The file uses pthreads, perf CPU maps, perf mutex/cond/stat helpers, futex wrappers, parse-options, Linux time constants, mlockall, and signal handling.

## Integration Points
`bench_futex_wake()` is declared in `bench.h` and shares the futex parameter structure and bucket reporting conventions with other futex benchmarks.

## Risks
The wait loop compares the `futex_wait()` return value to `EINTR`, while the wrapper returns syscall status and errno separately; this path should be treated carefully if modified. The fixed sleep before wake measurement is a readiness heuristic. A single futex concentrates all contention by design, and results depend on CPU affinity availability and kernel futex behavior.

## Test/Build Signals
Build requires pthreads and futex wrappers. Runtime signals include per-run and average wake latency, behavior under `--nwakes`, `--threads`, `--shared`, `--silent`, and mlock options, plus clean interruption through SIGINT.
