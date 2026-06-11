# Research: sources/llvm-project/clang/test/InterfaceStubs/var-template-specialization-decl.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/var-template-specialization-decl.cpp`
Purpose: verifies a constexpr variable-template computation materialized into a normal global is exported. Important symbols: `S9::value`, `CE2<T>`, and concrete `int a = CE2<int>;`. Integration: only `a` should appear in the stub. Risk/study: template metaprogramming is just a means to force constant evaluation.
