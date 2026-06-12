# Research: sources/llvm-project/compiler-rt/test/tsan/large_malloc_meta.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `large_malloc_meta.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Important runtime APIs exercised: `__atomic`, `atomic_*`, `free`, `malloc`, `mmap`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__atomic`, `atomic_*`, `free`, `malloc`, `mmap`.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `sys/mman.h`
- Linux/glibc interceptors
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Address-space layout and mapping limits can affect reproducibility, especially under constrained runners.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, RUN=1, UNSUPPORTED=1.
- Expected output/report markers include `DONE`.
- Gating/retry metadata: ios.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
