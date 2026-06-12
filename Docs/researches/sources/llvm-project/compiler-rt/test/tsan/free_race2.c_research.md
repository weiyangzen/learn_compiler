# Research: sources/llvm-project/compiler-rt/test/tsan/free_race2.c

## Purpose
creates use-after-free or deallocation races for ThreadSanitizer to report in `free_race2.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `foo`, `baz`, `bar`, `main`, `mem`.
- Important runtime APIs exercised: `free`, `malloc`, `read`, `write`.

## Control Flow
Key execution symbols are `foo`, `baz`, `bar`, `main`, `mem`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `free`, `malloc`, `read`, `write`.

## Dependencies
- system/library include(s): `stdlib.h`
- lit RUN pipeline: %clang_tsan -O1 %s -o %t && %deflake %run %t | FileCheck %s; %clang_tsan -O1 -DACCESS_OFFSET=4 %s -o %t && %deflake %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=8, RUN=2.
- Expected output/report markers include `WARNING: ThreadSanitizer`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
