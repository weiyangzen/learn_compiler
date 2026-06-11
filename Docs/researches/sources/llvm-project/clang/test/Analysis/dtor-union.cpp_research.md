# Research: sources/llvm-project/clang/test/Analysis/dtor-union.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/dtor-union.cpp`
Tests union destructor semantics under destructor inlining. The union’s own destructor should run for stack and heap objects, but inactive `InlineDtor` members should not be treated as individually destroyed in these constructions.
