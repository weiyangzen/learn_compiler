# Research: sources/llvm-project/compiler-rt/test/tsan/ignore_lib6.cpp

## Purpose
validates ignorelist or ignored-library behavior around races and synchronization in `ignore_lib6.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `libfunc`.
- Shared/static state includes `volatile long long data[kThreads]`.
- Important runtime APIs exercised: `dlopen`, `dlsym`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`, `libfunc`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `dlfcn.h`, `errno.h`, `libgen.h`, `stdio.h`, `stdlib.h`, `string`, `sys/mman.h`
- POSIX pthread runtime
- lit RUN pipeline: rm -rf %t-dir; mkdir %t-dir; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Timing-dependent scheduling may make the test sensitive to slow or overloaded bots.
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=2, REQUIRES=1, RUN=5, UNSUPPORTED=2.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `DONE`.
- Gating/retry metadata: stable-runtime; target=powerpc64le{{.*}}; target={{.*netbsd.*}}.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
