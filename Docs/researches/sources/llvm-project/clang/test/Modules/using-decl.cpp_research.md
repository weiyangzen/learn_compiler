# Research: sources/llvm-project/clang/test/Modules/using-decl.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/using-decl.cpp`
- Purpose: comprehensive test of conflicting hidden using-declarations before and after importing additional modules.
- Important symbols/configuration: `EARLY_IMPORT` changes when `using_decl.a` is imported; local namespace `Y` plus global `using` declarations create potential conflicts, then `@import using_decl.b;` makes several uses ambiguous while leaving struct-type contexts valid.
- Dependencies/integration: depends on module imports `using_decl.a` and `using_decl.b` from `Inputs`; expected notes compare candidates in this file and `using-decl-b.h`.
- Risks/study notes: the mixed cases (`_mixed_1` through `_mixed_6`) are the key study aid because they separate value/function ambiguities from type-only names that remain usable.
