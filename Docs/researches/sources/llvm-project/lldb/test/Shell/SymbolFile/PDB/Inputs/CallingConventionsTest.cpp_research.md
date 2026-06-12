# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/CallingConventionsTest.cpp

## Purpose
Input fixture for PDB calling-convention decoding tests.

## Important APIs/Data Structures
Defines free functions using cdecl, `__stdcall`, `__fastcall`, `__vectorcall`, and member `S::FuncThisCall`.

## Control Flow
`main` calls or references the convention-specific functions so the compiler emits function type records into PDB debug info.

## Dependencies
Requires a compiler that accepts MSVC calling convention attributes, normally clang-cl or MSVC in the parent test.

## Integration Points
Supports LLDB PDB type tests that verify call-convention fields become correct function types and method declarations.

## Risks
Non-Windows targets or unsupported attributes can alter or reject the source. Unreferenced functions may be removed if parent build flags change.

## Test/Build Signals
No local RUN lines; parent checks should confirm each function type has the expected convention.
