# Research: sources/llvm-project/compiler-rt/test/tsan/java_find.cpp

## Purpose
exercises ThreadSanitizer Java heap, lock, move, and symbolization interfaces in `java_find.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `verify_find`, `main`.
- Shared/static state includes `int const kHeapSize = 1024 * 1024`.
- Important runtime APIs exercised: `__tsan`, `malloc`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `verify_find`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__tsan`, `malloc`.

## Dependencies
- local include(s): `java.h`
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Integrates with the local Java interface declarations shared by Java-mode tests.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=1.
- Expected output/report markers include `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
