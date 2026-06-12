# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/VariablesLocationsTest.cpp

## Purpose
Input fixture for PDB variable-location tests involving calling conventions and stack/register locations.

## Important APIs/Data Structures
Defines `foo(short,float)` with `__fastcall`, `bar(int)`, and `main(int,char**)` with local and argument variables.

## Control Flow
The parent debugger stops at chosen lines and queries variable locations and values as control moves through `main`, `bar`, and `foo`.

## Dependencies
Requires an MSVC-compatible compiler for `__fastcall` and PDB location records.

## Integration Points
Feeds LLDB/PDB tests that validate parameter and local variable locations across functions and calling conventions.

## Risks
Optimization level and calling convention lowering can move variables between registers and memory. Parent tests should pin build flags.

## Test/Build Signals
No local RUN lines; parent tests supply LLDB commands and checks.
