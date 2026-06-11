# Research: sources/llvm-project/clang/test/Analysis/ctu/diag/load-threshold.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/diag/load-threshold.cpp`
Tests the `ctu-import-cpp-threshold` limit and one-time remark emission. `foo`, `bar`, and `third` are ordered so the first load succeeds, the second hits the threshold and emits a remark once, and later blocked imports fail silently even across a second entry point.
