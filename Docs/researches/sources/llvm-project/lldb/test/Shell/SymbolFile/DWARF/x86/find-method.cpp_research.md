# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-method.cpp

## Purpose
This test validates basic method lookup for classes/structs across regular DWARF, Mach-O DWARF, and DWARF v5 accelerator tables.

## Important APIs/data structures
The source defines `A::foo()`, `B::foo()`, and `C::foo()` with different C++ record forms. It uses `lldb-test symbols --find=function --function-flags=method`.

## Control flow
The source is built for Linux without pubnames, macOS, and Linux DWARF v5 with pubnames, then each artifact is searched for method name `foo`.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `llvm-readobj`, `lldb-test`, and `FileCheck`.

## Integration points
It tests LLDB method indexing, class-scope demangling, and accelerator-table behavior for method names.

## Risks
Method searches may miss class entries when pubnames are enabled, treat static/free functions as methods, or drop one record kind.

## Test/build signals
Expected results include `A::foo()`, `B::foo()`, and `C::foo()` with their Itanium mangled names, plus a `.debug_names` check in the accelerated configuration.
