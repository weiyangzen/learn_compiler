# Research: sources/llvm-project/compiler-rt/test/tsan/halt_on_error.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `halt_on_error.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `X`.
- Important runtime APIs exercised: `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`, `X`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %env_tsan_opts=halt_on_error=1 %deflake %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=2, CHECK-NOT=1, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
