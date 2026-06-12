# Research: sources/llvm-project/compiler-rt/test/tsan/fiber_from_thread.cpp

## Purpose
exercises ThreadSanitizer fiber switching APIs and stack/context tracking in `fiber_from_thread.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `func`, `main`, `orig_fiber2`, `orig_fiber1`, `fiber`, `var`.
- Shared/static state includes `int var`.
- Important runtime APIs exercised: `__tsan`, `pthread_create`, `pthread_join`, `read`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `func`, `main`, `orig_fiber2`, `orig_fiber1`, `fiber`, `var`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `sanitizer_common/sanitizer_ucontext.h`, `test.h`
- POSIX pthread runtime
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=1, UNSUPPORTED=1, XFAIL=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `PASS`.
- Gating/retry metadata: tvos, watchos; ios && !iossim.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
