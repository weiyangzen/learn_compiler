# Research: sources/llvm-project/lldb/unittests/SBTestingSupport/CMakeLists.txt

## Purpose
This CMake file builds the `lldbSBUtilityHelpers` helper library for LLDB SB API tests.

## Important APIs/Data Structures
It marks the directory `EXCLUDE_FROM_ALL` and calls `add_lldb_library` for `SBTestUtilities.cpp`. Link components include LLVM `Support`; link libraries include `liblldb`, `lldbUtilityHelpers`, and `llvm_gtest`.

## Control Flow
CMake creates a helper library rather than a standalone test executable. The exclusion property keeps it out of broad all-target builds unless something needs it.

## Dependencies
Dependencies are the public SB API library, LLDB utility test helpers, LLVM support, and GoogleTest.

## Integration Points
The library packages shared SB test helper functions such as target/core loading for reuse by other unit tests.

## Risks
Because it links `liblldb`, build configuration and exported SB symbols matter. `EXCLUDE_FROM_ALL` means consumers must explicitly depend on it.

## Test/Build Signals
Successful build signals that SB helper utilities compile and link against the SB API and testing support stack.
