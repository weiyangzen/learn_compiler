# Research: sources/llvm-project/compiler-rt/test/tsan/must_deadlock.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `must_deadlock.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `pthread_mutex_t mu1, mu2`, `pthread_barrier_t barrier`.
- Important runtime APIs exercised: `pthread_barrier_wait`, `pthread_create`, `pthread_join`, `pthread_mutex_destroy`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `read`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `pthread.h`, `stdio.h`, `unistd.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan %s -o %t; not %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.
- Deadlock detector expectations depend on deterministic lock-order construction and may be noisy if the test races with teardown.

## Test/Build Signals
- Directive summary: CHECK=1, RUN=2, XFAIL=1.
- Expected output/report markers include `lock-order-inversion`.
- Gating/retry metadata: *.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
