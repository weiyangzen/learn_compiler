# Research: sources/llvm-project/lldb/unittests/SymbolFile/NativePDB/CMakeLists.txt

## Purpose
This CMake file defines the `SymbolFileNativePDBTests` LLDB unit-test target. It wires the NativePDB test sources into the LLDB test build and declares the libraries and LLVM components needed to exercise NativePDB functionality.

## Important APIs/Data Structures
The main build API is `add_lldb_unittest(SymbolFileNativePDBTests ...)`. The source list contains `PdbFPOProgramToDWARFExpressionTests.cpp` and `UdtRecordCompleterTests.cpp`. Link declarations include LLVM `Support` and `DebugInfoPDB`, plus LLDB libraries such as `lldbCore`, `lldbHost`, `lldbSymbol`, `lldbPluginSymbolFileNativePDB`, and `lldbUtilityHelpers`.

## Control Flow
CMake evaluates this file during LLDB unit-test configuration, creates the test target, compiles the listed sources, and links the required dependencies. There is no runtime control flow in this file.

## Dependencies
It depends on LLDB's CMake test helpers and on the NativePDB plugin target being available. The linked LLVM PDB component is required by the tested code paths.

## Integration Points
This file is the build-system integration point for NativePDB unit tests. If a new NativePDB test source is added, it must be listed here or otherwise included by the surrounding build.

## Risks
Missing link dependencies can produce platform-specific build failures. Omitting a source from this list silently drops its tests from `SymbolFileNativePDBTests`.

## Test/Build Signals
The signal is successful generation, compilation, linking, and execution of the `SymbolFileNativePDBTests` target. Link failures indicate stale dependency declarations.
