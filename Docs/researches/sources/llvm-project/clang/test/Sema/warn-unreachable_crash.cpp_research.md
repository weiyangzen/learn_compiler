# Research: sources/llvm-project/clang/test/Sema/warn-unreachable_crash.cpp

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unreachable_crash.cpp`
Regression against crashes in unreachable-code analysis on `__fp16` and `_Float16` comparisons. The expected output is mainly “no crash” plus one unreachable branch warning in each function. Integration role is robustness of constant-range reasoning over half-precision types.
