# Research: sources/llvm-project/clang/test/DebugInfo/CXX/scoped-class.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/scoped-class.cpp`
Regression test ensuring a forward-declared scoped enum nested in a class is emitted once, even though it is created while building its own declaration context. The risk is duplicate `DICompositeType` nodes for the same enum under re-entrant context construction.
