# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/PointerTypeTest.cpp

## Purpose
Input fixture for pointer and pointer-to-member style PDB type decoding.

## Important APIs/Data Structures
Defines `main`, local pointer forms, `struct ST`, and member function `ST::f(int)`.

## Control Flow
The parent build emits pointer-related type records through local declarations and member usage, then debugger-side checks query those types.

## Dependencies
Depends on C++ compiler PDB type emission; no external headers are required.

## Integration Points
Supports LLDB/PDB tests for pointer type spelling, member function ownership, and local type records.

## Risks
Unused declarations may be optimized away if build flags change. Pointer spelling can vary between readers.

## Test/Build Signals
No local RUN lines; parent tests provide FileCheck assertions.
