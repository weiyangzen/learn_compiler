# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety.cpp`
Baseline access-group test for `vectorize(assume_safety)` and `interleave(assume_safety)`. It verifies loads/stores carry `!llvm.access.group` and loop metadata reflects unroll disable plus width/interleave policy; this is a core front-end aliasing hint regression.
