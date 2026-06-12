# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/VBases.cpp

## Purpose
Compact input for virtual base class layout tests.

## Important APIs/Data Structures
Defines `A`, `B`, and `C : virtual A, virtual B`, plus `main`.

## Control Flow
`main` instantiates or references `C` so the compiler emits virtual base layout information into the PDB.

## Dependencies
Depends on C++ virtual inheritance support and parent PDB build settings.

## Integration Points
Supports LLDB tests for virtual base discovery, base offsets, and UDT layout reconstruction from PDB.

## Risks
Virtual base layout is ABI-specific; checks must match the MSVC-compatible ABI used by the parent build.

## Test/Build Signals
No local RUN lines; parent tests inspect virtual base records.
