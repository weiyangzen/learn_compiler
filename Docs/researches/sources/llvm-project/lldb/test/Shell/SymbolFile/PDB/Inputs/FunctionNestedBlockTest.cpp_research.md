# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/FunctionNestedBlockTest.cpp

## Purpose
Input fixture for PDB nested lexical block tests.

## Important APIs/Data Structures
Defines `main` with nested block scopes and locals in a compact source file.

## Control Flow
The parent test compiles it, then inspects PDB lexical block and local variable records associated with nested source scopes.

## Dependencies
Depends only on C++ compilation by the parent test.

## Integration Points
Feeds LLDB tests that verify nested block scope reconstruction from PDB debug information.

## Risks
Removing block scopes or changing local usage can prevent the compiler from emitting the intended lexical records.

## Test/Build Signals
No local RUN lines; parent checks validate nested block structure.
