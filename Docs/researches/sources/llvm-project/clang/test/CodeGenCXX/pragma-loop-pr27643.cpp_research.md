# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-pr27643.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-pr27643.cpp`
Validates interaction between `vectorize(enable)` and `vectorize_width(1/2)`, especially that width `1` alone does not imply enable while width `2` does. Risk is duplicated or incorrectly implied vectorization metadata.
