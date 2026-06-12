# Research: sources/llvm-project/compiler-rt/test/tsan/memcmp_race.cpp

## Purpose
Creates a focused ThreadSanitizer race regression in `memcmp_race.cpp` and checks whether the expected report appears or is suppressed.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `sink`.
- Shared/static state includes `static volatile int size = 1`, `static volatile int sink`, `static volatile int size = 4`.
- Important runtime APIs exercised: `memcmp`, `memcpy`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`, `sink`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `string.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %deflake %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=8, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
