# Research: sources/llvm-project/compiler-rt/test/tsan/force_background_thread.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `force_background_thread.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Important runtime APIs exercised: `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t; %deflake %env_tsan_opts=force_background_thread=0:verbosity=1:memory_limit_mb=1000 %run %t 2>&1 | FileCheck %s --implicit-check-not "memory flush check"; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Timing-dependent scheduling may make the test sensitive to slow or overloaded bots.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, RUN=4, UNSUPPORTED=1.
- Gating/retry metadata: darwin.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
