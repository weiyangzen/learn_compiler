# Research: sources/llvm-project/clang/test/Analysis/cxx20-range-for-cfg.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx20-range-for-cfg.cpp`
CFG dump test for a C++20 range-for with an init-statement and temporary array range. It checks the lowered `__range1/__begin1/__end1` form and the placement of `A`’s implicit destructor block.
