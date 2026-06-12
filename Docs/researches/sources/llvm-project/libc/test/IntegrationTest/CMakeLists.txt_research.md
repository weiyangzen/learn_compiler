# Research: sources/llvm-project/libc/test/IntegrationTest/CMakeLists.txt

## Purpose
Defines libc test framework or test-suite build targets for `sources/llvm-project/libc/test/IntegrationTest`.

## Important APIs/Data Structures
CMake commands/targets observed: none.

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
