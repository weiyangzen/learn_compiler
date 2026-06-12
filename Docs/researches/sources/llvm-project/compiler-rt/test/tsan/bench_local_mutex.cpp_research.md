# Research: sources/llvm-project/compiler-rt/test/tsan/bench_local_mutex.cpp

## Purpose
acts as a ThreadSanitizer microbenchmark or stress workload rather than a diagnostic-only regression in `bench_local_mutex.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `thread`, `bench`, `mtx`.
- Important runtime APIs exercised: `malloc`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `read`.

## Control Flow
Key execution symbols are `thread`, `bench`, `mtx`. The core path is built around calls to `malloc`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `read`.

## Dependencies
- local include(s): `bench.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan %s -o %t; %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Integrates with the local benchmark harness rather than standalone assertion code.

## Risks
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, RUN=2, UNSUPPORTED=1.
- Expected output/report markers include `DONE`.
- Gating/retry metadata: darwin.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
