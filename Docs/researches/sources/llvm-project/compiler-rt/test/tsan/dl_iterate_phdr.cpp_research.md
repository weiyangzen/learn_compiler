# Research: sources/llvm-project/compiler-rt/test/tsan/dl_iterate_phdr.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `dl_iterate_phdr.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `callback`, `main`.
- Shared/static state includes `int exported_var = 0`.
- Important runtime APIs exercised: `close`, `dl_iterate_phdr`, `dlclose`, `dlopen`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `callback`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`, `test.h`
- system/library include(s): `dlfcn.h`, `link.h`, `string.h`, `string`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan -O1 %s -DBUILD_SO -fPIC -shared -o %t-so.so; %clangxx_tsan -O1 %s %link_libcxx_tsan -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=2, UNSUPPORTED=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Gating/retry metadata: darwin.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
