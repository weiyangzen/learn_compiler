# Research: sources/llvm-project/compiler-rt/test/tsan/barrier.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `barrier.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `int data[2][kSize]`, `pthread_barrier_t barrier`, `int left = idx - 1 >= 0 ? prev[idx - 1] : 0`, `int right = idx + 1 < kSize ? prev[idx + 1] : 0`.
- Important runtime APIs exercised: `pthread_barrier_wait`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `stdio.h`, `stdlib.h`, `pthread.h`, `unistd.h`
- POSIX pthread runtime
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=1, UNSUPPORTED=1.
- Expected output/report markers include `data race`, `DONE`.
- Gating/retry metadata: darwin.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
