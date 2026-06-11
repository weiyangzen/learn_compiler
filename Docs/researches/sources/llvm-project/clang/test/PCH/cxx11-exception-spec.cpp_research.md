# Research: sources/llvm-project/clang/test/PCH/cxx11-exception-spec.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx11-exception-spec.cpp`
Purpose: chained-PCH test for `noexcept(expr)` on function templates and defaulted constructors. Important symbols are `template<int n> int f() noexcept(n % 2)`, `g`, and `A` with defaulted ctors in phase 2, then final static_asserts on `noexcept(f<0>())` and `f<1>()`. Dependencies/integration: dependent exception-spec instantiation and update records across chained ASTs. Risk/study note: exception specs are part of type identity, so delayed completion matters.
