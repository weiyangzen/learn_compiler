# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/ast-functions-msvc.cpp

## Purpose
This MSVC-only wrapper ensures the same NativePDB function AST expectations from `ast-functions.cpp` also hold when the object is built by MSVC.

## Important APIs/data structures
The file delegates source content to `%S/ast-functions.cpp` and reuses `%p/Inputs/ast-functions.lldbinit` plus `FileCheck` patterns from the shared C++ file.

## Control flow
The `%build --compiler=msvc` command builds the shared source, then LLDB runs the function AST lldbinit script and checks against `ast-functions.cpp`.

## Dependencies
It requires the `msvc` feature, `%build`, MSVC, `%lldb`, and `FileCheck`.

## Integration points
It compares NativePDB AST reconstruction for MSVC-produced PDBs against clang-cl-produced PDBs.

## Risks
MSVC CodeView differences may expose parser gaps not visible in clang-cl output; this wrapper has no declarations of its own, so path assumptions matter.

## Test/build signals
Passing output matches the function declaration checks in `ast-functions.cpp` for `main`, `static_fn`, and `varargs_fn`.
