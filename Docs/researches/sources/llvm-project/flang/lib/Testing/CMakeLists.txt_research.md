# Research: sources/llvm-project/flang/lib/Testing/CMakeLists.txt

## Purpose
Builds a lightweight non-GTest testing support library for standalone Flang test executables.

## Important APIs/Data Structures
Defines `NonGTestTesting` from `testing.cpp` and `fp-testing.cpp`, assigns it to the Flang tests folder, and selects LLVM linkage either through the monolithic `LLVM` dylib or the `Support` component library.

## Control Flow
CMake creates the excluded-from-all library, maps LLVM components when needed, and links the target. There is no installation or test discovery logic here; consumers opt in explicitly.

## Dependencies
Depends on LLVM CMake variables `LLVM_LINK_LLVM_DYLIB` and helper `llvm_map_components_to_libnames`. Source dependencies are the local testing and floating-point environment helpers.

## Integration Points
Integrated by non-GTest unit tests that use Flang's small `testing::` assertion API or host floating-point environment wrappers instead of GoogleTest.

## Risks
Risks include missing LLVM Support linkage, accidental inclusion in default builds, and portability problems in `fp-testing.cpp` surfacing through this library.

## Test/Build Signals
Build signal is successful construction of `NonGTestTesting` when requested. Test signal is non-GTest unit binaries linking and reporting pass/fail through the helper library.
