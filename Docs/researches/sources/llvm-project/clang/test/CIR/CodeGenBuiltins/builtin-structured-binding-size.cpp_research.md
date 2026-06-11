# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-structured-binding-size.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-structured-binding-size.cpp`
- Purpose: checks compile-time evaluation of `__builtin_structured_binding_size` for a simple aggregate type.
- Important symbols: `struct S { int a; double b; char c; }` and constant result `3` stored/returned.
- Dependencies/integration/risk/study notes: front-end-only trait-style builtin; risk is mainly incorrect counting rules if bindings for fields vs base classes ever diverge.
