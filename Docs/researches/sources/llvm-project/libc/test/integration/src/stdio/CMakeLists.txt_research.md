# Research: sources/llvm-project/libc/test/integration/src/stdio/CMakeLists.txt

## Purpose
Registers stdio integration coverage, including sprintf sizing and optional GPU stdio subtests.

## Important APIs and Data Structures
CMake targets/declarations `stdio-integration-tests`, `sprintf_size_test`, `sprintf_size_test_no_sprintf`, `subdirectory:${LIBC_TARGET_OS}`.

## Control Flow
CMake processes this file declaratively, creating or extending `stdio-integration-tests`, `sprintf_size_test`, `sprintf_size_test_no_sprintf`, `subdirectory:${LIBC_TARGET_OS}` and adding dependencies/subdirectories so the parent test target can build or run them.

## Dependencies
No textual includes are present; dependencies are expressed by CMake declarations or shared constants.

## Integration Points
This is itself an integration point: parent CMake files include it to register test targets, dependencies, or child directories in the LLVM libc test graph.

## Risks
Incorrect target dependencies or conditional registration can omit coverage or break only selected build configurations.

## Test and Build Signals
Successful CMake configure/generation should expose `stdio-integration-tests`, `sprintf_size_test`, `sprintf_size_test_no_sprintf`, `subdirectory:${LIBC_TARGET_OS}` without unresolved dependencies.
