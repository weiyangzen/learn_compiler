# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/find-functions.cpp

## Purpose
This test comprehensively validates NativePDB function lookup for free functions, static functions, varargs functions, methods, virtual methods, static methods, overloads, and absent method-filter results.

## Important APIs/data structures
It defines `Struct` with simple, virtual, static, protected/private overloaded methods; `Class` with overloaded/static methods; free overloaded `overloaded_method`; `static_fn`; `varargs_fn`; globals `s` and `c`; and `main`.

## Control flow
The source is compiled with clang-cl, linked to a PDB, then many `lldb-test symbols --find=function` queries run with `--function-flags=full|method|base` and different names.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `lldb-test`, and `FileCheck`.

## Integration points
It covers NativePDB function indexing, demangled qualified names, method/free-function classification, overload result sets, virtual/static method flags, and negative lookup handling.

## Risks
Function flags can be interpreted inconsistently, causing static methods to appear as instance methods, overloads to collapse, or free functions to be returned for method-only queries.

## Test/build signals
Expected prefixes validate `main`, `static_fn`, `varargs_fn`, individual `Struct::` methods, overloaded groups, `Class::` methods, free overloads, and `FIND-NO-FUNCTION` cases.
