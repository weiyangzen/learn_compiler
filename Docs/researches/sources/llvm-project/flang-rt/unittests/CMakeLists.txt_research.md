# Research: sources/llvm-project/flang-rt/unittests/CMakeLists.txt

## Purpose
Defines the flang-rt unit-test build infrastructure, including shared targets, GoogleTest setup, helper functions for gtest and non-gtest unit tests, platform-dependent dependent libraries, and subdirectory inclusion.

## Important APIs/data structures
Creates `FlangRTUnitTests`, calls `build_gtest`, adds dependencies to `flang-rt-test-depends`, and defines `add_flangrt_unittest_offload_properties`, `add_flangrt_dependent_libs`, `add_flangrt_unittest`, and `add_flangrt_nongtest_unittest`.

## Control flow
The file exits early while cross-compiling, builds or imports GoogleTest, wires `FlangRTUnitTests` and `flang_rt.runtime.unittest` into the test dependency target, applies warning suppression, defines helper functions, and enters `Evaluate` and `Runtime` subdirectories.

## Dependencies
Depends on LLVM CMake testing helpers, gtest availability, target `flang_rt.runtime.unittest`, optional CUDA offload configuration, MSVC builtins library variables, Apple POSIX feature behavior, and `NonGTestTesting`.

## Integration points
All listed runtime and evaluate tests are built through these helper functions. It also connects unit-test binaries back to the lit suites configured under `test/Unit` and `test/NonGtestUnit`.

## Risks
Cross-compiling disables the whole unit-test tree. Platform-specific dependent-library handling can cause linker differences on Windows and Apple. CUDA device symbol resolution is conditional and must match offload support.

## Test/build signals
Configuration should create `FlangRTUnitTests`; non-slow non-gtest tests are dependencies of that target, while GoogleTest binaries link their requested runtime libraries.
