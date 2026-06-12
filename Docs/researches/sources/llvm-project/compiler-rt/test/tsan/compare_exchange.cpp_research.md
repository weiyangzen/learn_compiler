# Research: sources/llvm-project/compiler-rt/test/tsan/compare_exchange.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `compare_exchange.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `f1`, `f2`, `main`, `node`, `MemOrdSuccFail`.
- Shared/static state includes `int val`, `std::atomic<node *> _nodes[NUM_THREADS] = {}`, `int ords = 0`.
- Important runtime APIs exercised: `atexit`, `dup`, `read`, `std::atomic`, `std::thread`.

## Control Flow
Key execution symbols are `f1`, `f2`, `main`, `node`, `MemOrdSuccFail`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `std::thread`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `atomic`, `cassert`, `stdio.h`, `thread`
- lit RUN pipeline: %clangxx_tsan -O1 %s %link_libcxx_tsan -o %t && %deflake %env_tsan_opts=atexit_sleep_ms=50 %run %t 2>&1 | FileCheck --check-prefix=CHECK-REPORT %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK-REPORT=6, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`, `ThreadSanitizer: reported`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
