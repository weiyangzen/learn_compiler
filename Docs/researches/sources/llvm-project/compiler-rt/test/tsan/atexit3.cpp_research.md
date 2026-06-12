# Research: sources/llvm-project/compiler-rt/test/tsan/atexit3.cpp

## Purpose
tests process-exit callbacks and ThreadSanitizer cleanup/reporting interactions in `atexit3.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `atexit5`, `atexit4`, `atexit3`, `atexit2`, `atexit1`, `atexit0`, `main`.
- Important runtime APIs exercised: `atexit`, `read`.

## Control Flow
Key execution symbols are `atexit5`, `atexit4`, `atexit3`, `atexit2`, `atexit1`, `atexit0`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `atexit`, `read`.

## Dependencies
- system/library include(s): `stdio.h`, `stdlib.h`
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=2, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
