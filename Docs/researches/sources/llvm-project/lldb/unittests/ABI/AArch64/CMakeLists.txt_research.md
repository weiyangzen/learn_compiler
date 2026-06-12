# Research: sources/llvm-project/lldb/unittests/ABI/AArch64/CMakeLists.txt

## Purpose
Defines the AArch64 ABI unit-test executable.

## Important APIs/data structures
Uses `add_lldb_unittest(ABIAArch64Tests ...)` with `ABIAArch64Test.cpp`, LLVM components `Support` and `AArch64`, and libraries `lldbTarget` and `lldbPluginABIAArch64`.

## Control flow
CMake registers one test target and wires its compile sources and link dependencies.

## Dependencies
Depends on LLDB unit-test CMake helpers and the LLVM AArch64 target component.

## Integration points
Integrated through the parent ABI CMake file, which conditionally adds this directory when AArch64 is enabled.

## Risks
If AArch64 target support is not built, this target must not be entered. Missing plugin linkage would surface as unresolved ABI symbols.

## Test/build signals
Build signal is successful creation and linkage of `ABIAArch64Tests`; runtime signal is the gtest executable passing.
