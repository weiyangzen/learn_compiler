# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-followup_outer.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-followup_outer.cpp`
Similar to the previous file, but the stacked pragmas apply to the outer loop. It verifies the exact followup chain from distribute to vectorize to unroll-and-jam to unroll/pipeline metadata; risk is metadata order or omission after pragma stacking.
