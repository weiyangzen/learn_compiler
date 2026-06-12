# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/function-types-classes.cpp

## Purpose
This test verifies NativePDB display of function signatures involving class, struct, enum, namespace-qualified, pointer, reference, and template class types.

## Important APIs/data structures
It defines helper template `MakeResult`, signature-generation templates, `struct S`, `class C`, `enum E`, and namespace-scoped types under `A::B`, then creates function-typed globals.

## Control flow
The source is compiled with clang-cl, linked to a PDB, and inspected through `Inputs/function-types-classes.lldbinit`.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It exercises NativePDB type lookup inside function signatures, class/enum type printing, namespace qualification, and pointer/reference type modifiers.

## Risks
Function signature printing can lose qualification or substitute incomplete class placeholders, making displayed types unusable for expression evaluation.

## Test/build signals
Expected checks validate the exact LLDB-rendered function pointer/reference signatures for class and namespace-qualified type combinations.
