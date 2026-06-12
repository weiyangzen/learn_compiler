# Research: sources/llvm-project/compiler-rt/test/tsan/atomic_free.cpp

## Purpose
checks ThreadSanitizer instrumentation of atomic operations and their race-reporting contract in `atomic_free.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Important runtime APIs exercised: `__atomic`, `atomic_*`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %deflake %run %t 2>&1 | FileCheck %s; %clangxx_tsan -O1 %s -o %t -fno-sanitize-thread-atomics && not %deflake %run %t 2>&1 \; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NO-ATOMICS-NOT=1, RUN=5.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
