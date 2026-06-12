# Research: sources/llvm-project/compiler-rt/test/tsan/fork_multithreaded3.cpp

## Purpose
checks ThreadSanitizer behavior across fork and process-lifetime transitions in `fork_multithreaded3.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Important runtime APIs exercised: `fork`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `fork`, `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `stdlib.h`, `stdio.h`, `errno.h`, `pthread.h`, `unistd.h`, `sys/types.h`, `sys/wait.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Fork behavior under sanitizer runtime state is sensitive to atfork handling and child-process output ordering.

## Test/Build Signals
- Directive summary: CHECK=2, RUN=1.
- Expected output/report markers include `data race`, `OK`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
