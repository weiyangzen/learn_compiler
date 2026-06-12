# Research: sources/llvm-project/compiler-rt/test/tsan/munmap_clear_shadow.c

## Purpose
Contains a focused ThreadSanitizer regression test in `munmap_clear_shadow.c` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `thread_params`.
- Important runtime APIs exercised: `__tsan`, `free`, `mmap`, `munmap`, `pthread_create`, `pthread_join`, `read`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `main`, `thread_params`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `assert.h`, `pthread.h`, `stdint.h`, `stdio.h`, `sys/mman.h`, `unistd.h`
- POSIX pthread runtime
- ThreadSanitizer public interface hooks
- Linux/glibc interceptors
- lit RUN pipeline: %clang_tsan %s -o %t && %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Address-space layout and mapping limits can affect reproducibility, especially under constrained runners.
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK-NOT=1, RUN=1, UNSUPPORTED=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Gating/retry metadata: darwin,target={{.*(freebsd|netbsd|solaris|haiku).*}}.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
