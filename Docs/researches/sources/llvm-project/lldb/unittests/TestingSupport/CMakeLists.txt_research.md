# Research: sources/llvm-project/lldb/unittests/TestingSupport/CMakeLists.txt

## Purpose
This CMake file defines shared LLDB unit-test helper infrastructure for utility-level testing support and includes Host and Symbol helper subdirectories.

## Important APIs/Data Structures
The main build artifact is `lldbUtilityHelpers`, built from `MockTildeExpressionResolver.cpp` and `TestUtilities.cpp`. It links LLVM `Support` and `ObjectYAML`, plus `lldbUtility` and `llvm_gtest`.

## Control Flow
The directory is marked `EXCLUDE_FROM_ALL`, then the helper library is declared, link dependencies are attached, and `add_subdirectory(Host)` and `add_subdirectory(Symbol)` extend the helper set.

## Dependencies
Dependencies are expressed through CMake `LINK_COMPONENTS` and `LINK_LIBS`, not through C++ includes.

## Integration Points
Unit tests can link `lldbUtilityHelpers` for test-file, YAML, JSON, and tilde-resolution support.

## Risks
Missing helper sources or link libraries will break many unrelated unit tests. `EXCLUDE_FROM_ALL` means these helpers build only when referenced.

## Test/Build Signals
Build failures here usually surface as unresolved helper symbols or missing CMake targets in downstream unit tests.
