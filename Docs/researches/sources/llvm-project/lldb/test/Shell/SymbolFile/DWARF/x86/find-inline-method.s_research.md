# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-inline-method.s

## Purpose
This hand-authored DWARF test verifies that LLDB can find an inlined static class method when searching for methods by name.

## Important APIs/data structures
The assembly encodes a source model with `struct S`, static method `S::inl(int)`, external function `external(int)`, and a `DW_TAG_inlined_subroutine` referencing the abstract method. It emits `.debug_str`, `.debug_abbrev`, and `.debug_info`.

## Control flow
`llvm-mc` assembles the object, `ld.lld` links it with separate-code layout, and `lldb-test symbols --find=function --name=inl --function-flags=method` inspects the linked binary.

## Dependencies
The test requires `lld`, `llvm-mc`, `ld.lld`, `lldb-test`, and `FileCheck`.

## Integration points
It probes LLDB inline-block construction, abstract-origin/specification handling, method classification, and block-range printing for inlined subroutines.

## Risks
A regression may find only the containing function, omit the inlined method block, or fail to classify the inline entry as a method because the concrete DIE lacks direct class nesting.

## Test/build signals
Expected output shows function `_Z8externali`, a block range at `0x00201000-0x00201002`, and an inline range named `inl` with mangled name `_ZN1S3inlEi`.
