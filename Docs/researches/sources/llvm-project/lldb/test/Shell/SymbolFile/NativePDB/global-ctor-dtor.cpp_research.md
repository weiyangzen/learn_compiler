# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/global-ctor-dtor.cpp

## Purpose
This test verifies NativePDB AST dumping for compiler-generated global constructor and destructor helper functions around a static class member.

## Important APIs/data structures
`struct A` has a destructor, `struct B` owns static `A glob`, and `main` is present to link the program. The compiler emits dynamic initializer and atexit destructor helpers.

## Control flow
The file is compiled with clang-cl using options that keep predictable helper symbols, linked with force enabled, then `lldb-test symbols --dump-ast` inspects the AST.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `lldb-test`, and `FileCheck`.

## Integration points
It targets NativePDB handling of compiler-generated functions, static data members, destructors, and AST declaration ordering.

## Risks
Generated helper functions can be filtered out, misnamed, or attached to the wrong declaration context, reducing LLDB's visibility into global initialization.

## Test/build signals
Expected AST output includes `~A()`, `A B::glob`, dynamic initializer/destructor helper functions for `glob`, `_GLOBAL__sub_I_global_ctor_dtor.cpp`, and `struct B { static A glob; }`.
