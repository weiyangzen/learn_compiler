# Research: sources/llvm-project/clang/test/Analysis/ArrayDelete.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/Analysis/ArrayDelete.cpp`
Analyzer regression for `cplusplus.ArrayDelete`, tracking dynamic type information through upcasts/downcasts before `delete[]`. The key contract is warning only when an array of derived objects is deleted through a base-class pointer type that does not match the allocated array element type, with note trails on each cast step.
