# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/fork_syscall.cpp

## Purpose
checks ThreadSanitizer behavior across fork and process-lifetime transitions in `fork_syscall.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `int counter`.
- Important runtime APIs exercised: `__sync`, `atexit`, `fork`, `pthread_create`, `read`, `syscall`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `fork`, `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `../test.h`, `syscall.h`
- system/library include(s): `errno.h`, `sys/types.h`, `sys/wait.h`
- POSIX pthread runtime
- Linux syscall ABI
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %env_tsan_opts=atexit_sleep_ms=50 %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Integrates with the local Linux syscall wrapper header shared by syscall tests.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Non-portable Linux/glibc APIs require the feature gates and may fail on unsupported libc or kernel combinations.
- Fork behavior under sanitizer runtime state is sensitive to atfork handling and child-process output ordering.

## Test/Build Signals
- Directive summary: CHECK=1, RUN=1.
- Expected output/report markers include `OK`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
