# Research: sources/llvm-project/lldb/unittests/SymbolFile/CMakeLists.txt

## Purpose
This CMake file is the top-level build dispatcher for LLDB SymbolFile unit-test subdirectories. It selects which symbol-file plugin test suites are added to the build.

## Important APIs/Data Structures
The important CMake commands are `add_subdirectory(DWARF)`, `add_subdirectory(NativePDB)`, and conditional `add_subdirectory(PDB)` guarded by `LLVM_ENABLE_DIA_SDK`.

## Control Flow
CMake always descends into `DWARF` and `NativePDB`. It only descends into `PDB` when the DIA SDK is enabled, which typically applies to environments capable of building DIA-backed PDB tests.

## Dependencies
This file depends on the existence of sibling `DWARF`, `NativePDB`, and optionally `PDB` test directories. The `PDB` branch depends on the LLVM CMake option `LLVM_ENABLE_DIA_SDK`.

## Integration Points
The file controls whether SymbolFile unit-test targets are visible to the overall LLDB unit-test build. It is the integration point between the parent LLDB unit-test CMake hierarchy and plugin-specific SymbolFile test suites.

## Risks
Adding or removing subdirectories changes which plugin tests are built. The `PDB` condition must remain aligned with platform/toolchain availability for DIA SDK headers and libraries, or CMake configuration can fail.

## Test/Build Signals
Successful configuration should create DWARF and NativePDB unit-test targets, plus PDB tests only when `LLVM_ENABLE_DIA_SDK` is true.
