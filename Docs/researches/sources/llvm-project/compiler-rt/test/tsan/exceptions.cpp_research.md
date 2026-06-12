# Research: sources/llvm-project/compiler-rt/test/tsan/exceptions.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `exceptions.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `throws_int`, `callee_throws`, `throws_catches_rethrows`, `callee_rethrows`, `throws_and_catches`, `nested_try`, `nested_try2`, `ClassWithDestructor`, `local_object_then_throw`, `cpp_object_with_destructor`, `recursive_call`, `multiframe_unwind`, `longjmp_unwind`, `recursive_call_longjmp`, `... (2 more)`.
- Important runtime APIs exercised: `__tsan`, `longjmp`, `setjmp`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `throws_int`, `callee_throws`, `throws_catches_rethrows`, `callee_rethrows`, `throws_and_catches`, `nested_try`, `nested_try2`, `ClassWithDestructor`, `local_object_then_throw`, `cpp_object_with_destructor`, `... (6 more)`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__tsan`, `longjmp`, `setjmp`.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `setjmp.h`
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clangxx_tsan -O0 %s -o %t && %run %t 2>&1 | FileCheck %s; %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=2.
- Expected output/report markers include `OK`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
