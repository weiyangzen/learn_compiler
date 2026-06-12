# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/class_layout.cpp

## Purpose
This test verifies NativePDB class, union, inheritance, anonymous member, and padding layout as observed through LLDB expression evaluation.

## Important APIs/data structures
The source defines records such as `A`, `B`, and `C` with scalar fields, unions, nested anonymous structures, and layout-sensitive values consumed by lldbinit expressions.

## Control flow
The file is compiled with clang-cl and linked to a PDB. LLDB runs `Inputs/class_layout.lldbinit`, evaluating expressions against globals and fields.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It targets NativePDB record layout synthesis, field offsets, anonymous union/struct display, expression evaluation, and value object formatting.

## Risks
Wrong field offsets or missing anonymous members lead to incorrect expression values even if type names are reconstructed.

## Test/build signals
Expected output includes `expr a` printing `(d1 = 'a', d2 = 1, d3 = 2, d4 = 'b')`, union member accesses, and structured display for `c`.
