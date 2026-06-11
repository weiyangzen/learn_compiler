# Research: sources/llvm-project/clang/test/Modules/var-templates.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/var-templates.cpp`
- Purpose: verifies IR emission for a variable template instantiated across modules.
- Important symbols/configuration: module `A` defines `template<int> int n = 42;`, module `B` imports `A` and returns `n<0>` from `f()`, final TU imports `B` and calls `f()` from `g()`.
- Dependencies/integration: inline module definitions; `FileCheck` expects `@_Z1nILi0EE = linkonce_odr global i32 42, comdat`.
- Risks/study notes: important ABI point is linkage of variable template instantiations under modules; `linkonce_odr`/COMDAT must be preserved.
