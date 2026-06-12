# Research: sources/llvm-project/compiler-rt/test/tsan/custom_mutex3.cpp

## Purpose
validates custom mutex annotations and user-defined synchronization modeling in `custom_mutex3.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `long data`.
- Important runtime APIs exercised: `__tsan`, `pthread_create`, `pthread_join`, `read`, `write`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `custom_mutex.h`
- POSIX pthread runtime
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clangxx_tsan -O1 --std=c++11 %s -o %t; %env_tsan_opts=report_destroy_locked=0 %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Integrates with the local custom mutex helper used by multiple annotation tests.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=2.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
