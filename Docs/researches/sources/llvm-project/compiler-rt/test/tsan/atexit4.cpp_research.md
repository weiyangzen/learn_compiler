# Research: sources/llvm-project/compiler-rt/test/tsan/atexit4.cpp

## Purpose
tests process-exit callbacks and ThreadSanitizer cleanup/reporting interactions in `atexit4.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `race`, `main`, `X`, `data`.
- Shared/static state includes `int data = 0`.
- Important runtime APIs exercised: `atexit`, `pthread_create`, `pthread_join`, `read`, `write`.

## Control Flow
Key execution symbols are `race`, `main`, `X`, `data`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %deflake %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=8, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
