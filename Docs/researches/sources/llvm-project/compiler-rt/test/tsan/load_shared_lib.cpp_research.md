# Research: sources/llvm-project/compiler-rt/test/tsan/load_shared_lib.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `load_shared_lib.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `init_so`, `race_two_threads`, `main`.
- Shared/static state includes `int GLOB_SHARED = 0`, `int GLOB = 0`.
- Important runtime APIs exercised: `dlopen`, `dlsym`, `pthread_create`, `pthread_join`, `read`, `write`.

## Control Flow
Key execution symbols are `init_so`, `race_two_threads`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`, `test.h`
- system/library include(s): `dlfcn.h`, `string`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -DBUILD_SO -fPIC -shared -o %t-so.so; %clangxx_tsan -O1 %s %link_libcxx_tsan -o %t -rdynamic && %deflake %run %t | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=2, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
