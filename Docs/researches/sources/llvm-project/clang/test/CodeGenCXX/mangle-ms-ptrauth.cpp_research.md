# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-ptrauth.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-ptrauth.cpp`
Purpose: tests MS ABI spelling for pointer-authenticated pointer types on AArch64 Windows. `S<int * __ptrauth(...)>`, `foo(int * __ptrauth(...) *)`, and `template void foo<...>` cover globals, function params, and template arguments. Integration role: niche but ABI-relevant support for ptrauth qualifiers in mangled types. Risk: these qualifiers are easy to drop during canonicalization or substitution.
