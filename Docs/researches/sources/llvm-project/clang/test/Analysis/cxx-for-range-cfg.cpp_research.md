# Research: sources/llvm-project/clang/test/Analysis/cxx-for-range-cfg.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-for-range-cfg.cpp`
Syntax/CFG crash regression for range-for over a temporary array of vectors. The only real symbol is `rdar11671507_vector`; the risk area is CFG construction for array temporaries created inside the range expression.
