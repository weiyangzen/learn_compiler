# Research: sources/llvm-project/clang/test/Analysis/exprwithcleanups-lifetime-marker-cfg.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exprwithcleanups-lifetime-marker-cfg.cpp`
- Purpose: CFG-lifetime test for materialization temporary expressions collected in `FullExprCleanup`.
- Important symbols: `TrivialDtor`, `NonTrivialDtor`, `foo`, `bar`, functions `f` and `g`.
- Integration/risk notes: checks lifetime-marker collection points for temporaries in calls and default arguments when `cfg-lifetime=true`.
