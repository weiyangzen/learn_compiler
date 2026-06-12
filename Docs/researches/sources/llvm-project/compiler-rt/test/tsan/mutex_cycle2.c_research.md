# Research: sources/llvm-project/compiler-rt/test/tsan/mutex_cycle2.c

## Purpose
tests mutex correctness diagnostics, lock-order tracking, or annotation behavior in `mutex_cycle2.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `pthread_mutex_t mu1, mu2`.
- Important runtime APIs exercised: `pthread_mutex_destroy`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `read`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `pthread_mutex_destroy`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `read`.

## Dependencies
- system/library include(s): `pthread.h`, `stdio.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan %s -o %t; not %run %t 2>&1 | FileCheck %s; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Deadlock detector expectations depend on deterministic lock-order construction and may be noisy if the test races with teardown.

## Test/Build Signals
- Directive summary: CHECK=1, RUN=8.
- Expected output/report markers include `lock-order-inversion`, `PASS`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
