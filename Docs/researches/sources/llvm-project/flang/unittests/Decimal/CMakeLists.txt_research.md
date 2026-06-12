# Research: sources/llvm-project/flang/unittests/Decimal/CMakeLists.txt

## Purpose
This CMake file registers the non-GoogleTest decimal conversion executables used by Flang's decimal library tests. It keeps the decimal test binaries in the current binary directory and declares the two standalone programs.

## Important APIs/Data Structures
- `set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR})` controls where the test executables are emitted.
- `add_flang_nongtest_unittest(quick-sanity-test ...)` builds the fast decimal smoke test.
- `add_flang_nongtest_unittest(thorough-test ...)` builds the exhaustive decimal round-trip test.
- Both targets link through the Flang non-gtest unit-test helper infrastructure.

## Control Flow
CMake first sets the runtime output directory, then declares `quick-sanity-test` from `quick-sanity-test.cpp`, and finally declares `thorough-test` from `thorough-test.cpp`. There is no conditional logic or extra target property manipulation.

## Dependencies
The listed source files depend on `flang/Decimal/decimal.h` and LLVM support output streams. This build file depends on Flang's CMake helper macro for non-gtest unit tests.

## Integration Points
The targets are integrated into the Flang unit-test build through the parent unittests CMake hierarchy. They exercise the Decimal library without GoogleTest, reporting failure through process exit status.

## Risks
The thorough test can be expensive because it iterates a very large float bit-pattern space. Any change to target naming or output placement can affect test runners that discover executables in the unit-test binary tree.

## Test/Build Signals
A successful configure should create `quick-sanity-test` and `thorough-test` targets. Build failure here usually indicates missing Decimal library linkage or breakage in `add_flang_nongtest_unittest`.
