# Research: sources/llvm-project/clang/test/OpenMP/split_range_for_diag.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_range_for_diag.cpp`
C++17 range-for codegen test for split, with emphasis on PreInit correctness and single evaluation of range expressions. `range_fill()` uses array `a[]`, and IR checks for `__range`, `__begin`, `__end`, two split IV phases, and calls to `body`. Dependencies are C++ range-for desugaring plus split transformation over non-index source syntax. Risk is duplicated range evaluation or broken iterator/bounds lowering after transformation.
