# Research: sources/linux/tools/perf/bench/futex-hash.c

## Purpose
This file benchmarks Linux futex hash lookup behavior by making many futex wait calls that are expected to fail with no blocking. The goal is to stress address hashing rather than waitqueue wakeup behavior.

## Important APIs/Data Structures
- `bench_futex_hash()` is the entry point.
- `struct worker` stores thread id, futex array, pthread handle, and operation count.
- Shared `params` controls threads, runtime, futexes per thread, private/shared futexes, mlock, and futex hash bucket requests.
- `workerfn()` loops over each worker's futex array and calls `futex_wait()` with an intentionally mismatched expected value.

## Control Flow
The entry point parses options, sets a SIGINT handler, optionally locks memory, defaults thread count to online CPUs, allocates workers and per-worker futex arrays, applies private futex flags and requested bucket count, and starts CPU-affined workers behind a condition-variable barrier. After sleeping for the requested runtime, it sets `done`, joins workers, computes per-thread operations/sec, updates aggregate throughput stats, frees futex arrays, and prints average throughput plus current futex hash bucket mode.

## Dependencies
The file uses pthreads, perf CPU maps, perf mutex/cond wrappers, perf stats, futex wrappers from `futex.h`, futex bucket helpers from `futex.c`, parse-options, signals, mlockall, and zalloc helpers.

## Integration Points
`bench_futex_hash()` is declared in `bench.h` and participates in the perf bench futex command group. It shares `bench__start/end/runtime` globals declared in `bench.h` and defined here.

## Risks
The error check uses `(!ret || errno != EAGAIN || errno != EWOULDBLOCK)`, where the two errno comparisons make the condition true for most errors; this is only warning behavior but should be reviewed if changed. Results are sensitive to CPU affinity availability, futex hash bucket prctl support, and memory allocation of potentially large futex arrays. The global `done` is a plain bool shared across threads.

## Test/Build Signals
Build requires pthreads, futex syscall wrappers, perf CPU map/stat utilities, and optional futex hash prctl constants. Runtime signals include expected high failure-rate futex waits, summary throughput, correct handling of `--shared`, `--futexes`, `--threads`, and bucket reporting.
