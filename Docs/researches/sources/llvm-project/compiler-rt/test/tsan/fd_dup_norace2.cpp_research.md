# Research: sources/llvm-project/compiler-rt/test/tsan/fd_dup_norace2.cpp

## Purpose
tests file-descriptor synchronization, descriptor identity, and race attribution in `fd_dup_norace2.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `fd`.
- Shared/static state includes `int fd`, `char buf`.
- Important runtime APIs exercised: `close`, `dup`, `dup2`, `pipe`, `pthread_create`, `pthread_join`, `read`, `socket`.

## Control Flow
Key execution symbols are `main`, `fd`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `sys/types.h`, `sys/stat.h`, `fcntl.h`, `errno.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
