# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop.cpp`
Broad golden test for `#pragma clang loop` parsing and lowering: vectorize/interleave/unroll/distribute, templates, constant expressions, fixed vs scalable widths, and followup vector metadata. It is the main general loop-hint integration test; any metadata schema or implication change will likely need updates here.
