# Research: sources/llvm-project/compiler-rt/test/tsan/fiber_cleanup.cpp

## Purpose
exercises ThreadSanitizer fiber switching APIs and stack/context tracking in `fiber_cleanup.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `count_memory_mappings`, `fiber_iteration`, `main`, `c`.
- Shared/static state includes `char proc_file_name[128]`, `long line_count = 0`, `pthread_mutex_t mutex`.
- Important runtime APIs exercised: `__tsan`, `close`, `fclose`, `fopen`, `free`, `mmap`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `read`, `signal`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `count_memory_mappings`, `fiber_iteration`, `main`, `c`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__tsan`, `close`, `fclose`, `fopen`, `free`, `mmap`, `pthread_mutex_init`, `pthread_mutex_lock`, `... (3 more)`.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `pthread.h`, `sys/types.h`, `unistd.h`
- POSIX pthread runtime
- ThreadSanitizer public interface hooks
- Linux/glibc interceptors
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Address-space layout and mapping limits can affect reproducibility, especially under constrained runners.
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, REQUIRES=1, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `PASS`.
- Gating/retry metadata: linux.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
