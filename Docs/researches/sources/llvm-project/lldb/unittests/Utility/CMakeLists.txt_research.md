# Research: sources/llvm-project/lldb/unittests/Utility/CMakeLists.txt

## Purpose
Defines the LLDB `UtilityTests` unit-test target and registers structured-data JSON input fixtures.

## Important APIs/Data Structures
Uses CMake helpers `add_lldb_unittest` and `add_unittest_inputs`. The target lists many utility test `.cpp` files and declares `LINK_COMPONENTS` `Support` and `TargetParser`, plus `LINK_LIBS` `lldbUtility`, `lldbUtilityHelpers`, and `LLVMTestingSupport`.

## Control Flow
CMake collects source files into `UtilityTests`, links LLDB/LLVM support libraries, declares JSON fixture names in `test_inputs`, and copies/registers those inputs for runtime tests.

## Dependencies
Depends on LLDB's CMake test infrastructure, LLVM support components, and the listed source/input files.

## Integration Points
This is the build integration point for all LLDB utility unit tests, including many files in this work item and additional utility tests not researched here.

## Risks
Removing a source silently drops test coverage. Missing link libraries or omitted input registration can cause build or runtime failures in tests that load JSON fixtures.

## Test/Build Signals
The primary signal is whether the `UtilityTests` target configures, builds, links, and can find `StructuredData-*.json` at test runtime.
