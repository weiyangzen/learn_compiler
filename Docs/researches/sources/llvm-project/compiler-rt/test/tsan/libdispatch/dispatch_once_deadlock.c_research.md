# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/dispatch_once_deadlock.c

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `dispatch_once_deadlock.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `f`, `__tsan_on_report`, `main`.
- Shared/static state includes `static dispatch_once_t onceToken`, `pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER`.
- Important runtime APIs exercised: `__tsan`, `dispatch_once`, `pthread_mutex_unlock`, `read`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `f`, `__tsan_on_report`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__tsan`, `dispatch_once`, `pthread_mutex_unlock`, `read`.

## Dependencies
- local include(s): `../test.h`
- system/library include(s): `dispatch/dispatch.h`, `pthread.h`, `stdio.h`
- POSIX pthread runtime
- libdispatch/Blocks runtime
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clang_tsan %s -o %t; not %env_tsan_opts=ignore_noninstrumented_modules=0 %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Depends on libdispatch and Blocks support; missing runtime features should be handled by lit gating.
- Deadlock detector expectations depend on deterministic lock-order construction and may be noisy if the test races with teardown.

## Test/Build Signals
- Directive summary: CHECK=5, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
