# Research: sources/llvm-project/compiler-rt/test/tsan/dtls.c

## Purpose
Contains a focused ThreadSanitizer regression test in `dtls.c` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `GetTls`.
- Shared/static state includes `char path[4096]`.
- Important runtime APIs exercised: `dlopen`, `dlsym`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`, `GetTls`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `assert.h`, `dlfcn.h`
- POSIX pthread runtime
- lit RUN pipeline: %clang_tsan %darwin_min_target_with_tls_support %s -o %t; %clang_tsan %darwin_min_target_with_tls_support %s -DBUILD_SO -fPIC -o \; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Timing-dependent scheduling may make the test sensitive to slow or overloaded bots.
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=4, XFAIL=1.
- Expected output/report markers include `data race`, `DONE`.
- Gating/retry metadata: target={{.*netbsd.*}}.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
