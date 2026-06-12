# Research: sources/llvm-project/compiler-rt/test/tsan/longjmp4.cpp

## Purpose
checks non-local control transfer interactions with ThreadSanitizer stack tracking in `longjmp4.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `bar`, `foo`, `badguy`, `mymain`, `main`.
- Shared/static state includes `pthread_mutex_t mtx`.
- Important runtime APIs exercised: `longjmp`, `memcpy`, `pthread_mutex_destroy`, `pthread_mutex_init`, `pthread_mutex_lock`, `read`, `setjmp`.

## Control Flow
Key execution symbols are `bar`, `foo`, `badguy`, `mymain`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `longjmp`, `memcpy`, `pthread_mutex_destroy`, `pthread_mutex_init`, `pthread_mutex_lock`, `read`, `setjmp`.

## Dependencies
- system/library include(s): `pthread.h`, `stdio.h`, `stdlib.h`, `setjmp.h`, `string.h`
- POSIX pthread runtime
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %deflake %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=5, CHECK-NOT=1, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `destroy of a locked mutex`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
