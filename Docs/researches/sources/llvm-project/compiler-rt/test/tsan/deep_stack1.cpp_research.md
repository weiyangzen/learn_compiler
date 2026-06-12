# Research: sources/llvm-project/compiler-rt/test/tsan/deep_stack1.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `deep_stack1.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `foo`, `RoundUp`, `main`, `X`, `N`, `F`, `stack_size`.
- Important runtime APIs exercised: `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `foo`, `RoundUp`, `main`, `X`, `N`, `F`, `stack_size`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t -DORDER1 && %deflake %run %t | FileCheck %s; %clangxx_tsan -O1 %s -o %t -DORDER2 && %deflake %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=2, RUN=2.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
