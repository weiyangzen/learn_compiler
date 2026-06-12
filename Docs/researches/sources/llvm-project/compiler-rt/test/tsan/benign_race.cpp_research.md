# Research: sources/llvm-project/compiler-rt/test/tsan/benign_race.cpp

## Purpose
Creates a focused ThreadSanitizer race regression in `benign_race.cpp` and checks whether the expected report appears or is suppressed.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `Global`, `WTFGlobal`.
- Shared/static state includes `int Global`, `int WTFGlobal`.
- Important runtime APIs exercised: `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`, `Global`, `WTFGlobal`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK-NOT=1, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `OK`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
