# Research: sources/llvm-project/compiler-rt/lib/orc/tests/unit/CMakeLists.txt

## Purpose

`tests/unit/CMakeLists.txt` lists ORC runtime unit-test sources and registers them as a generated compiler-rt test executable when tests can be executed.

## Important APIs and Data Structures

The main variable is `UNITTEST_SOURCES`, containing ADT, bitmask enum, C API, common logger, endian, error, executor address/symbol, RTTI, interval map/set, unit-test main, unique function, wrapper function, simple packed serialization, and string-pool tests. The build call is `add_orc_unittest(OrcUnitTest SOURCES ${UNITTEST_SOURCES})` guarded by `COMPILER_RT_CAN_EXECUTE_TESTS`.

## Control Flow

CMake collects all unit-test source names. If the build configuration can execute tests, it asks the parent macro to generate one `OrcUnitTest` binary per supported architecture, including gtest and linking the ORC runtime test library.

## Dependencies

The file depends on the parent `add_orc_unittest` macro and compiler-rt test variables. It also depends on the listed test files and gtest support being available in the source tree.

## Integration Points

This is the unit-test registration point for ORC runtime headers and low-level utilities. The specific listed files in this work item contribute ADT, bitmask enum, C API, common logger, and endian coverage.

## Risks

Tests are not generated when `COMPILER_RT_CAN_EXECUTE_TESTS` is false, which can hide runtime-only failures in cross builds. The source list must stay synchronized with files present in the unit directory.

## Test and Build Signals

Build signals include generated `OrcUnitTest-<arch>-Test` targets and successful gtest linkage. Test signals include all listed unit suites running under the compiler-rt test harness.
