# Research: sources/llvm-project/clang/test/Analysis/inlining/dyn-dispatch-bifurcate.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/dyn-dispatch-bifurcate.cpp`
Purpose: exercises dynamic-bifurcate IPA mode, where virtual calls may split into a concrete and an unknown path. Important symbols are `A::get`, `testBifurcation`, `testKnown`, `testNew`, and `ReinterpretDisruptsDynamicTypeInfo::Child::foo`, the last showing reinterpret casts should destroy reliable dynamic-type knowledge. Dependency is `ipa=dynamic-bifurcate` plus `debug.ExprInspection`. Study note: expected dual results (`TRUE` and `UNKNOWN`) are intentional evidence of path bifurcation rather than flaky precision.
