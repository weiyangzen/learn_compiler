# Research: sources/llvm-project/compiler-rt/test/tsan/compare_exchange_acquire_fence.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `compare_exchange_acquire_fence.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `Thread1`, `main`, `b`.
- Shared/static state includes `bool expected = false`.
- Important runtime APIs exercised: `__tsan`, `atomic_*`, `read`, `std::atomic`, `std::thread`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `Thread1`, `main`, `b`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `std::thread`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `atomic`, `sanitizer/tsan_interface.h`, `stdbool.h`, `stdio.h`, `thread`
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clangxx_tsan -O1 %s %link_libcxx_tsan -o %t && %run %t 2>&1

## Integration Points
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: RUN=1.
- Expected output/report markers include `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
