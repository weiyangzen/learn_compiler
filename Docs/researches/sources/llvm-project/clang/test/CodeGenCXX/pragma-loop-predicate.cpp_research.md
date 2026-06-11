# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-predicate.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-predicate.cpp`
Covers `vectorize_predicate(enable/disable)` combined with vectorization enable/disable and width `1` vs `4`. It is mainly about front-end policy: which combinations imply `vectorize(enable)`, which collapse to width-1 nonvectorized loops, and when predicate metadata should be ignored.
