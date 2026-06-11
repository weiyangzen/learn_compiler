# Research: sources/llvm-project/clang/test/PCH/cxx1y-deduced-return-type.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx1y-deduced-return-type.cpp`
Purpose: chained-PCH regression for deduced return type update records. Important symbols are `auto &f(int&)`, template `decltype(auto) g(T&)`, phase-2 definition of `f`, and final `int &k = g(n);`. Dependencies/integration: return type completion after initial declaration in a prior AST layer. Risk/study note: without the update record, `g` cannot type-check its call to `f`.
