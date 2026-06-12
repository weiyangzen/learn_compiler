# Research: sources/llvm-project/compiler-rt/test/tsan/bench.h

## Purpose
Provides the common benchmark harness used by ThreadSanitizer benchmark-style tests in this subset, including timing, thread creation, and shared benchmark entry points.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `start_thread_group`, `bench_nthread`, `bench_niter`, `bench_mode`.
- Shared/static state includes `int bench_nthread`, `int bench_niter`, `int bench_mode`.
- Important runtime APIs exercised: `malloc`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`, `start_thread_group`, `bench_nthread`, `bench_niter`, `bench_mode`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `time.h`
- POSIX pthread runtime

## Integration Points
- Integration is through the compiler-rt TSan lit suite: the source is compiled with TSan instrumentation and observed through process output/exit status.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Expected output/report markers include `DONE`.
