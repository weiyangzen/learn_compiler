# Research: sources/llvm-project/compiler-rt/test/tsan/libcxx/std_shared_ptr.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `std_shared_ptr.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `t1`, `t2`.
- Shared/static state includes `int v1 = 0`, `int v2 = 0`.
- Important runtime APIs exercised: `read`, `std::thread`.

## Control Flow
Key execution symbols are `main`, `t1`, `t2`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `std::thread`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `stdio.h`, `memory`, `thread`
- lit RUN pipeline: %clangxx_tsan -O1 %s %link_libcxx_tsan -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=1.
- Expected output/report markers include `data race`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
