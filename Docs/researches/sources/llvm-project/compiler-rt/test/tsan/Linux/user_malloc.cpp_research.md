# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/user_malloc.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `user_malloc.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `free`, `main`.
- Shared/static state includes `static int first = 0`.
- Important runtime APIs exercised: `__sync`, `free`, `malloc`, `read`.

## Control Flow
Key execution symbols are `free`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__sync`, `free`, `malloc`, `read`.

## Dependencies
- system/library include(s): `stdio.h`, `stdlib.h`
- lit RUN pipeline: %clangxx_tsan -c -O1 -fno-sanitize=thread %s -o %t.o; %clangxx_tsan -O1 %s %t.o -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
