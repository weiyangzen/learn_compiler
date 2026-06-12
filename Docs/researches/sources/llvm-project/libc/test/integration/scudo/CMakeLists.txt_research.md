# Research: sources/llvm-project/libc/test/integration/scudo/CMakeLists.txt

## Purpose
Defines Scudo integration test executables and allocator entrypoint-library wiring, including the expected-crash child program.

## Important APIs and Data Structures
CMake targets/declarations `libc_for_scudo_integration_test`, `libc-scudo-integration-test`, `libc-gwp-asan-uaf-should-crash`.

## Control Flow
CMake processes this file declaratively, creating or extending `libc_for_scudo_integration_test`, `libc-scudo-integration-test`, `libc-gwp-asan-uaf-should-crash` and adding dependencies/subdirectories so the parent test target can build or run them.

## Dependencies
No textual includes are present; dependencies are expressed by CMake declarations or shared constants.

## Integration Points
This is itself an integration point: parent CMake files include it to register test targets, dependencies, or child directories in the LLVM libc test graph.

## Risks
Incorrect target dependencies or conditional registration can omit coverage or break only selected build configurations. Expected termination must be isolated so the harness distinguishes intentional crashes from infrastructure failures.

## Test and Build Signals
Successful CMake configure/generation should expose `libc_for_scudo_integration_test`, `libc-scudo-integration-test`, `libc-gwp-asan-uaf-should-crash` without unresolved dependencies.
