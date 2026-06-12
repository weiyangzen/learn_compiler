# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-method-local-struct.cpp

## Purpose
This test ensures method lookup returns both a namespace/global struct method and a method on a local struct with the same basename.

## Important APIs/data structures
The source defines global `struct sbar` with out-of-line `foo()` and a local `struct sbar` inside `ffbar()` with inline `foo()`. The search API is `lldb-test symbols --find=function --function-flags=method`.

## Control flow
The file is compiled as a macOS x86-64 object and searched for method name `foo`.

## Dependencies
It uses `%clangxx`, `lldb-test`, and `FileCheck`.

## Integration points
It covers DWARF method indexing for local classes, demangled local-scope names, and method filtering.

## Risks
LLDB may ignore local class methods, merge local and global names, or produce unstable mangled names for local scopes.

## Test/build signals
The expected output contains `sbar::foo()` with `_ZN4sbar3fooEv` and `ffbar()::sbar::foo()` with `_ZZ5ffbarvEN4sbar3fooEv`.
