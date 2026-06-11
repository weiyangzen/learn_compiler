# Research: sources/llvm-project/clang/test/Analysis/cxx-inherited-ctor-is-skipped-as-top-level.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-inherited-ctor-is-skipped-as-top-level.cpp`
Scheduling test for top-level analysis roots. With progress output enabled, `c()` and the real constructor `a::a(int)` should be analyzed, but the inherited-constructor entry `b::a(int)` must not be scheduled as its own top-level function.
