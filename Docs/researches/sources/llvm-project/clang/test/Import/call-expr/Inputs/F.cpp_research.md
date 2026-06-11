# Research: sources/llvm-project/clang/test/Import/call-expr/Inputs/F.cpp

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Import/call-expr/Inputs/F.cpp`
Purpose: fixture for ADL on ordinary and operator calls. Important symbols: `NS::X`, `NS::f(X)`, `NS::operator+(X,X)`, and unqualified uses `f(x)` and `x + x` inside `::f()`. Integration role: provides importer-visible call expressions that require argument-dependent lookup metadata. Risk/study note: unqualified `f(x)` inside global `f()` is intentionally a name-lookup edge case.
