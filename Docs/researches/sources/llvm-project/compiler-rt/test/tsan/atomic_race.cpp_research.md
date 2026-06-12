# Research: sources/llvm-project/compiler-rt/test/tsan/atomic_race.cpp

## Purpose
checks ThreadSanitizer instrumentation of atomic operations and their race-reporting contract in `atomic_race.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `Test`, `main`, `sink`.
- Important runtime APIs exercised: `__atomic`, `atomic_*`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `Test`, `main`, `sink`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %deflake %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=16, CHECK-NOT=4, RUN=1.
- Expected output/report markers include `data race`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
