# Research: sources/llvm-project/libc/test/CMakeLists.txt

## Purpose
Defines libc test framework or test-suite build targets for `sources/llvm-project/libc/test`.

## Important APIs/Data Structures
CMake commands/targets observed: `add_custom_target(libc-unit-tests`, `add_custom_target(libc-hermetic-tests`, `add_custom_target(exhaustive-check-libc`, `add_custom_target(libc-long-running-tests`, `add_custom_target(libc-unit-tests-build`, `add_custom_target(libc-hermetic-tests-build`, `add_custom_target(libc-integration-tests-build`, `add_custom_target(libc_include_tests-build`, `add_lit_testsuite(check-libc`, `add_subdirectory(UnitTest`, `add_subdirectory(src`, `add_subdirectory(utils`, `add_subdirectory(shared`, `add_subdirectory(include`, `add_subdirectory(IntegrationTest`, `add_subdirectory(integration`.

## Control Flow
CMake declares custom test aggregate targets, helper framework libraries, object libraries, and lit suites, then attaches dependencies for build-only and run targets.

## Dependencies
No C/C++ includes; dependencies are CMake target references inside this file.

## Integration Points
Connects unit, hermetic, integration, exhaustive, and include tests into the broader LLVM libc test workflow.

## Risks
Incorrect dependency wiring can skip tests, build them with the wrong framework variant, or make hermetic tests depend on hosted facilities.

## Test/Build Signals
CMake configure plus building `libc-unit-tests-build`, `libc-hermetic-tests-build`, integration build targets, and `check-libc` are the expected signals.
