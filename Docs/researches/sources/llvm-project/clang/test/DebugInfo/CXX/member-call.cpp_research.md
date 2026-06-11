# Research: sources/llvm-project/clang/test/DebugInfo/CXX/member-call.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/member-call.cpp`
Tests column-accurate call locations in chained member calls `f->foo()->bar()`, expecting distinct `!dbg` columns for the `foo` and `bar` calls on the same source line. It exercises member-call expression decomposition in standalone debug mode; regression risk is collapsing chained calls to a single coarse location.
