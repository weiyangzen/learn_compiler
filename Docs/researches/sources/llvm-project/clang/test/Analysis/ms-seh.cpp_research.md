# Research: sources/llvm-project/clang/test/Analysis/ms-seh.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/ms-seh.cpp`
Purpose: regression for Microsoft SEH support in the analyzer, specifically `__try`, `__except`, and `__leave`. Important configuration is Windows MSVC triple with `-fms-extensions`; integration role is CFG/control-flow stability so `__leave` does not crash and reachability is modeled sensibly after the block.
