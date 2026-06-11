# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-pipeline.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pipeline.cpp`
Hexagon-oriented loop test for `pipeline(disable)` and `pipeline_initiation_interval(10)`, including a nested case. It guards front-end emission of `llvm.loop.pipeline.*` metadata and ensures unannotated loops do not get it.
