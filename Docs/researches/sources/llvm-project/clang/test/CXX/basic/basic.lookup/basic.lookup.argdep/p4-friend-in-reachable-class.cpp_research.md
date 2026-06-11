# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p4-friend-in-reachable-class.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p4-friend-in-reachable-class.cpp`
Purpose: modules-focused ADL test ensuring friend operators declared in a reachable class definition are found after import. Important symbols: module interface exporting `A` with friend `operator+`, and `Use.cpp` calling `a + b`. Dependencies/integration: C++20 modules reachability combined with ADL friend visibility. Risks/study notes: reduced-module-interface coverage is included, so the rule must survive interface reduction.
