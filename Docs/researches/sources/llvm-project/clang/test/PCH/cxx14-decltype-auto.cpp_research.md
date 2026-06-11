# Research: sources/llvm-project/clang/test/PCH/cxx14-decltype-auto.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx14-decltype-auto.cpp`
Purpose: verifies `decltype(auto)` function templates can be stored in PCH and then instantiated in codegen. Important symbols are `template <typename T> constexpr decltype(auto) test(T)`, class `A`, and `auto s = test(A());`. Dependencies/integration: C++14 deduced return types via PCH. Risk/study note: compile/codegen-only smoke test.
