# Research: sources/llvm-project/compiler-rt/test/tsan/ignore_lib2.cpp

## Purpose
validates ignorelist or ignored-library behavior around races and synchronization in `ignore_lib2.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `libfunc`.
- Important runtime APIs exercised: `dlopen`, `read`.

## Control Flow
Key execution symbols are `main`, `libfunc`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `dlopen`, `read`.

## Dependencies
- system/library include(s): `dlfcn.h`, `stdio.h`, `libgen.h`, `string`
- lit RUN pipeline: rm -rf %t-dir; mkdir %t-dir; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=6.
- Expected output/report markers include `OK`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
