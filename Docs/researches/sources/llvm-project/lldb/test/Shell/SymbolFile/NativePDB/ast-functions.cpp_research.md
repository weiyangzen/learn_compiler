# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/ast-functions.cpp

## Purpose
This test verifies NativePDB reconstruction of free function declarations in LLDB's Clang AST.

## Important APIs/data structures
The source defines `static_fn`, `varargs_fn(int, int, ...)`, and `main(int, char **)`. The AST dump should include function declarations and parameter declarations.

## Control flow
The file is compiled with clang-cl CodeView debug info, linked with full PDB generation, then LLDB runs `ast-functions.lldbinit` and checks the AST dump.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit input script.

## Integration points
It covers NativePDB symbol parsing, function type construction, static linkage representation, varargs modeling, and AST dumping.

## Risks
Function prototypes can lose parameter names/types, static storage, or varargs markers during CodeView-to-Clang conversion.

## Test/build signals
Expected AST lines include `FunctionDecl main 'int (int, char **)'`, static `FunctionDecl static_fn 'int ()'`, and `FunctionDecl varargs_fn 'int (int, int, ...)'`.
