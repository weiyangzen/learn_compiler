# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/TypeQualsTest.cpp

## Purpose
Input fixture for PDB qualifier and reference type tests.

## Important APIs/Data Structures
Defines typedefs and functions using `const`, `volatile`, `__unaligned`, `__restrict`, lvalue references, rvalue references, and qualified pointers.

## Control Flow
The parent test compiles the functions so parameter type records encode qualifier combinations, then symbol/type checks inspect them.

## Dependencies
Requires an MSVC-compatible compiler for `__unaligned` and `__restrict` spellings.

## Integration Points
Supports LLDB/PDB type importer coverage for qualifiers, references, pointer qualifiers, and typedef preservation.

## Risks
Qualifier placement is subtle and output spelling can change. Non-MSVC targets may reject vendor qualifiers.

## Test/Build Signals
No local RUN lines; parent PDB tests observe qualifier reconstruction.
