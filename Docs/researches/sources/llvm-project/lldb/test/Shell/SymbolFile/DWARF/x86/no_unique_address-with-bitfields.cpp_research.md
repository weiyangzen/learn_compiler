# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/no_unique_address-with-bitfields.cpp

## Purpose
This test verifies LLDB AST reconstruction for `[[no_unique_address]]` empty fields adjacent to bitfields and unnamed bitfields.

## Important APIs/data structures
The source defines `Empty`, `Empty2`, `Empty3`, and records `Foo`, `ConsecutiveOverlap`, `MultipleAtOffsetZero`, `MultipleEmpty`, and `FieldBitfieldOverlap`, with globals `global` through `global5`.

## Control flow
The file is compiled with DWARF for Apple x86-64. LLDB prints globals and dumps the image AST; `FileCheck` validates field order, names, and bitfield widths.

## Dependencies
It uses `%clangxx`, `%lldb`, and `FileCheck`.

## Integration points
It targets DWARF record layout import, no-unique-address field recovery, bitfield width synthesis, AST dumping, and variable materialization.

## Risks
The comments note FIXME cases around unnamed bitfields. Regressions may drop empty fields, reorder overlapping fields, or assign incorrect bitfield widths.

## Test/build signals
Expected AST snippets show each record definition with `FieldDecl` entries for empty fields and bitfields, including constant-expression widths such as `1`, `3`, and `6`.
