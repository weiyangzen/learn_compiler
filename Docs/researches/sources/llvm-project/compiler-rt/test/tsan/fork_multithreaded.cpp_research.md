# Research: sources/llvm-project/compiler-rt/test/tsan/fork_multithreaded.cpp

## Purpose
checks ThreadSanitizer behavior across fork and process-lifetime transitions in `fork_multithreaded.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `int status = 0`.
- Important runtime APIs exercised: `fork`, `pthread_create`, `pthread_join`, `read`, `waitpid`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `fork`, `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `errno.h`, `sys/types.h`, `sys/wait.h`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %run %t 66 2>&1 | FileCheck %s -check-prefix=CHECK-DIE; %clangxx_tsan -O1 %s -o %t && %env_tsan_opts=die_after_fork=0 %run %t 2>&1 | FileCheck %s -check-prefix=CHECK-NODIE

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Fork behavior under sanitizer runtime state is sensitive to atfork handling and child-process output ordering.

## Test/Build Signals
- Directive summary: CHECK-DIE=1, CHECK-NODIE=1, CHECK-NODIE-NOT=2, RUN=2.
- Expected output/report markers include `OK`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
