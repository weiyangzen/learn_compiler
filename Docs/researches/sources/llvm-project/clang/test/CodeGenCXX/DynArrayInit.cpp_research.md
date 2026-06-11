# Research: sources/llvm-project/clang/test/CodeGenCXX/DynArrayInit.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/DynArrayInit.cpp`
Optimization regression ensuring placement-new zero-initialization of a small char array folds down so `f0()` returns constant zero at `-O3`. Integration role is scalar replacement/constant folding after array value-initialization.
