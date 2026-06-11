# Research: sources/llvm-project/clang/test/Sema/pragma-pipeline.cpp

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-pipeline.cpp`
Negative test for loop pipeline pragmas in C++11. It validates placement rules, integer/positive requirements for `pipeline_initiation_interval`, incompatibility with `pipeline(disable)`, and expectation that a loop immediately follows. This targets semantic validation of loop-hint pragmas.
