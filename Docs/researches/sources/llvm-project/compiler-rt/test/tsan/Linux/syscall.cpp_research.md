# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/syscall.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `syscall.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `int pipefd[2]`.
- Important runtime APIs exercised: `pipe`, `pthread_create`, `pthread_join`, `read`, `syscall`, `write`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `syscall.h`, `../test.h`
- system/library include(s): `errno.h`, `sys/types.h`, `sys/wait.h`
- POSIX pthread runtime
- Linux syscall ABI
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %deflake %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Integrates with the local Linux syscall wrapper header shared by syscall tests.

## Risks
- Non-portable Linux/glibc APIs require the feature gates and may fail on unsupported libc or kernel combinations.

## Test/Build Signals
- Directive summary: CHECK=8, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
