# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p4-cxx11.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p4-cxx11.cpp`
Purpose: positive C++11 test that qualified member calls like `b->X::f()` resolve `X` from the object type rather than outer typedefs. Important symbols: `A`, `B`, `C`, `D`, typedef `X`, functions `g` and `h`. Dependencies/integration: qualified member access lookup with class typedefs. Risks/study notes: tiny regression for a specific lookup priority rule.
