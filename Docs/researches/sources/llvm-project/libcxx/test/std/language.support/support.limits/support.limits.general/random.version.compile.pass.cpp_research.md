# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/random.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates feature-test macros from `<random>`, focusing on newer C++26 random library additions.

## Important APIs and data structures
The macros under test are `__cpp_lib_generate_random` with expected value `202403L` and `__cpp_lib_philox_engine` with expected value `202406L`. They correspond to standardized random generation facilities and the Philox engine.

## Control flow
The file includes `<random>` and `test_macros.h`, then runs through the normal `TEST_STD_VER` branches. All modes before C++26 reject these macros. The post-C++23 branch uses implementation-aware checks, requiring or suppressing the macros depending on libc++ availability.

## Dependencies
Dependencies are `<random>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` conditionals for libc++ implementation status.

## Integration points
This test connects C++26 random-library feature detection with `<version>` and the random header implementation. It documents the intended macro values even when libc++ may temporarily suppress unimplemented features.

## Risks
Both features are recent, so generated metadata can get ahead of implementation. Exposing the macros before the corresponding random APIs are complete would cause feature-detected code to compile the wrong path.

## Test/build signals
The test passes by compiling without `#error`. Any unexpected definition before C++26, missing C++26 definition, or value mismatch fails the compile.
