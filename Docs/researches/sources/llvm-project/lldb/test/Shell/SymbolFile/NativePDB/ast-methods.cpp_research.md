# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/ast-methods.cpp

## Purpose
This test verifies NativePDB reconstruction of C++ methods, including virtual, static, overloaded, varargs, and cv-qualified methods.

## Important APIs/data structures
`struct Struct` defines simple, virtual, static, overloaded, `const`, `volatile`, `const volatile`, and virtual-const methods. `main` references the type so debug info is emitted.

## Control flow
The file is compiled with clang-cl and linked to a PDB. LLDB runs an AST-dump script and `lldb-test symbols --dump-ast`; both are checked.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `lldb-test`, `FileCheck`, and `Inputs/ast-methods.lldbinit`.

## Integration points
It targets NativePDB method parsing, virtual/static flags, overload grouping, cv-qualifier propagation, and AST dumping through two LLDB entry points.

## Risks
CodeView method records can lose access, virtualness, static-ness, varargs, or cv qualifiers when converted to Clang declarations.

## Test/build signals
Expected checks include a `CXXRecordDecl struct Struct definition` and `CXXMethodDecl` entries for each method category under AST and symbol-dump prefixes.
