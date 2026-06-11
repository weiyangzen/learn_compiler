# Research: sources/llvm-project/clang/test/SemaCXX/invalid-constructor-init.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-constructor-init.cpp`
Purpose: crash-regression around invalid constructor/default-member initializers, constexpr evaluation, statement expressions, delegating constructors, and heap allocation in default initializers. Symbols/config: `X`, `X2`, `X3`, `CycleDelegate`, `X4`, and failed constant initializations `Z` and `s`. Dependencies/integration: recovery-AST mode is important because later constexpr evaluation touches the bad initializers. Risks/study: the delegation case explicitly guards against a bogus “delegation cycle” after an initializer error.
