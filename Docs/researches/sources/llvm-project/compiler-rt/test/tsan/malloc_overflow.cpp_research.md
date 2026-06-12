# Research: sources/llvm-project/compiler-rt/test/tsan/malloc_overflow.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `malloc_overflow.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `p`.
- Important runtime APIs exercised: `calloc`, `malloc`.

## Control Flow
Key execution symbols are `main`, `p`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `calloc`, `malloc`.

## Dependencies
- system/library include(s): `stdio.h`, `stdlib.h`
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t; %env_tsan_opts=allocator_may_return_null=1 %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK-NOT=2, RUN=2.
- Expected output/report markers include `OK`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
