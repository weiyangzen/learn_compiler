# Research: sources/llvm-project/flang-rt/unittests/Evaluate/CMakeLists.txt

## Purpose
Builds non-GoogleTest evaluation/runtime ABI tests for flang-rt.

## Important APIs/data structures
Uses `add_flangrt_nongtest_unittest` to define the `reshape` and `ISO-Fortran-binding` executables. Each test links against `flang_rt.runtime.unittest`.

## Control flow
CMake creates one `.test` executable for `reshape.cpp` and one for `ISO-Fortran-binding.cpp`, both excluded from the default all target but added to `FlangRTUnitTests` by the helper because they are not marked slow. The non-gtest lit suite later runs these executables directly.

## Dependencies
Depends on the helper function defined in `unittests/CMakeLists.txt`, `NonGTestTesting`, the listed source files, and `flang_rt.runtime.unittest`.

## Integration points
Connects tests that use `flang/Testing/testing.h` to the broader flang-rt test pipeline without requiring GoogleTest. These tests exercise descriptor, reshape, and ISO C binding APIs at runtime.

## Risks
Because these are executable tests rather than gtest cases, failures report through the custom testing harness. Missing linkage to runtime unittest support would prevent descriptor and runtime entry-point tests from linking.

## Test/build signals
Successful builds produce `reshape.test` and `ISO-Fortran-binding.test` or platform executable variants under the binary `unittests` tree.
