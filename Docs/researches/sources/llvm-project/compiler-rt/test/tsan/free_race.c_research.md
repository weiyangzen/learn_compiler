# Research: sources/llvm-project/compiler-rt/test/tsan/free_race.c

## Purpose
creates use-after-free or deallocation races for ThreadSanitizer to report in `free_race.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `mem`.
- Shared/static state includes `pthread_mutex_t mtx`.
- Important runtime APIs exercised: `free`, `malloc`, `pthread_create`, `pthread_join`, `pthread_mutex_destroy`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `read`, `write`.

## Control Flow
Key execution symbols are `main`, `mem`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- POSIX pthread runtime
- lit RUN pipeline: %clang_tsan -O1 %s -o %t; %deflake %run %t | FileCheck %s --check-prefix=CHECK-NOZUPP; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK-NOZUPP=8, CHECK-SUPP=2, RUN=3.
- Expected output/report markers include `WARNING: ThreadSanitizer`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
