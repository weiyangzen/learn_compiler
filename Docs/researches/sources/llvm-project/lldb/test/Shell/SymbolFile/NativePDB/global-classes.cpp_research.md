# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/global-classes.cpp

## Purpose
This large NativePDB test verifies display of global objects whose types exercise class layout, padding, inheritance, empty base optimization, static members, arrays, enums, and templates.

## Important APIs/data structures
The file defines `EnumType`, `ClassNoPadding`, `ClassWithPadding`, `EmptyBase`, `BaseClass<T>`, `DerivedClass`, `EBO`, `PaddedBases`, `Statics`, and additional global instances checked by the lldbinit script.

## Control flow
The source is compiled with clang-cl, keeping static consts, linked to a PDB, then LLDB runs `Inputs/globals-classes.lldbinit` to print globals.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It covers NativePDB global variable lookup, class layout reconstruction, inheritance/base offsets, enum display, static data members, arrays, and value-object formatting.

## Risks
Any layout or type reconstruction bug can surface as wrong field values, missing base classes, incorrect padding interpretation, or static members appearing as instance data.

## Test/build signals
Passing checks are extensive and come from `globals-classes.lldbinit`, comparing displayed object values against initialized field values and expected class structures.
