# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/type-definition-search.cpp

## Purpose
This test verifies LLDB can resolve forward-declared nested types when surrounding template arguments distinguish otherwise similar contexts.

## Important APIs/data structures
The source defines `template <char C> struct Outer { struct Inner {}; }` and `template <char C> struct ReferencesBoth` holding pointers to `Outer<'A'>::Inner` and `Outer<'B'>::Inner`.

## Control flow
The source is compiled as two translation units in three configurations: simple template names, debug type units, and both together. LLDB prints globals `both_a` and `both_b` with pointer-depth and type display enabled.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `%lldb`, and `FileCheck`.

## Integration points
It targets DWARF forward-declaration completion, template-context disambiguation, type-unit lookup, and global variable rendering.

## Risks
LLDB may resolve `Outer<'A'>::Inner` and `Outer<'B'>::Inner` to the same definition, especially when simplified names or type units remove local context from DIE names.

## Test/build signals
Expected output shows both `ReferencesBoth<'A'>` and `ReferencesBoth<'B'>` with distinct pointer fields typed as `Outer<'A'>::Inner *` and `Outer<'B'>::Inner *`.
