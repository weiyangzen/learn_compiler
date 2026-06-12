# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/bitfields.cpp

## Purpose
This test verifies NativePDB handling of C++ bitfield layout, display, and AST bit-width reconstruction.

## Important APIs/data structures
`struct Struct` contains signed, unsigned, and char bitfields with widths 1 through 15 and initialized values. `TheStruct` is a global instance displayed by LLDB.

## Control flow
The source is compiled with clang-cl and linked to a PDB. LLDB runs `Inputs/bitfields.lldbinit`, prints `target variable -T TheStruct`, and dumps the AST.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It tests NativePDB CodeView field-list parsing, bitfield offsets/widths, variable formatting, and Clang AST field-width expressions.

## Risks
Incorrect bitfield widths or signedness lead to wrong displayed values and invalid expression behavior for packed records.

## Test/build signals
Expected output shows each bitfield value and AST `FieldDecl` entries with `IntegerLiteral` widths such as `5`, `7`, `3`, `15`, `1`, `2`, and `3`.
