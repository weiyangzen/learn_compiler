# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/signal_in_futex_wait.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `signal_in_futex_wait.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `futex`, `Mutex`, `lock`, `unlock`, `SigprofHandler`, `InstallSignalHandler`, `main`, `sigaction`, `value`.
- Shared/static state includes `int value`.
- Important runtime APIs exercised: `__sync`, `futex`, `pthread_create`, `pthread_join`, `read`, `sigaction`, `signal`, `syscall`.

## Control Flow
Key execution symbols are `futex`, `Mutex`, `lock`, `unlock`, `SigprofHandler`, `InstallSignalHandler`, `main`, `sigaction`, `value`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `../test.h`
- system/library include(s): `errno.h`, `linux/futex.h`, `pthread.h`, `signal.h`, `stdio.h`, `sys/syscall.h`, `cassert`, `stdexcept`, `thread`, `sanitizer/linux_syscall_hooks.h`
- POSIX pthread runtime
- Linux syscall ABI
- Linux/glibc interceptors
- lit RUN pipeline: %clang_tsan %s -lstdc++ -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Integrates with the local Linux syscall wrapper header shared by syscall tests.

## Risks
- Non-portable Linux/glibc APIs require the feature gates and may fail on unsupported libc or kernel combinations.
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `PASS`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
