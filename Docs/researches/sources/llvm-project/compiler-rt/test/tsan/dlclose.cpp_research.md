# Research: sources/llvm-project/compiler-rt/test/tsan/dlclose.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `dlclose.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `sofunc`, `main`, `Closer`, `lib`.
- Important runtime APIs exercised: `close`, `dlclose`, `dlopen`, `dlsym`.

## Control Flow
Key execution symbols are `sofunc`, `main`, `Closer`, `lib`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `close`, `dlclose`, `dlopen`, `dlsym`.

## Dependencies
- system/library include(s): `stdio.h`, `dlfcn.h`, `stdio.h`, `stddef.h`, `unistd.h`, `string`
- lit RUN pipeline: %clangxx_tsan -O1 %s -DBUILD_SO -fPIC -shared -o %t-so.so; %clangxx_tsan -O1 %s %link_libcxx_tsan -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=2, CHECK-NOT=1, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
