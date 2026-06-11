# Research: sources/llvm-project/clang/test/Analysis/ctu/onego-indirect.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/onego-indirect.cpp`
Tests indirect CTU import reuse across top-level analyses. `adirectbaruser()` imports `bar()` first; later `baruser()` should sometimes see `bar` as imported and therefore yield both `TRUE` and `UNKNOWN` possibilities depending on bifurcation. Integration role is scheduling/state behavior of the CTU worklist.
