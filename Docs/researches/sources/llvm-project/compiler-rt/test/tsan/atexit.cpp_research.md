# Research: sources/llvm-project/compiler-rt/test/tsan/atexit.cpp

## Purpose
tests process-exit callbacks and ThreadSanitizer cleanup/reporting interactions in `atexit.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `Logger`, `log_from_atexit`, `main`.
- Important runtime APIs exercised: `atexit`.

## Control Flow
Key execution symbols are `Logger`, `log_from_atexit`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `atexit`.

## Dependencies
- system/library include(s): `stdio.h`, `stdlib.h`
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=3, RUN=1.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
