# Research: sources/llvm-project/clang/test/CXX/basic/basic.def.odr/p2-typeid.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.def.odr/p2-typeid.cpp`
Purpose: tests potentially-evaluated status for `typeid` operands, including polymorphic vs non-polymorphic cases and C++20 `consteval` interactions. Important symbols: `Poly`, `NonPoly`, template `X`, namespace `unevaluated`, `null_s/make_s/null_t/make_t`. Dependencies/integration: semantic rules around ODR-use, constant evaluation, warnings for side effects under `typeid`, and template instantiation diagnostics. Risks/study notes: combines several subtle standards rules; do not treat it as a single-feature test.
