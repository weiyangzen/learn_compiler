# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-initializer-aggregate.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-initializer-aggregate.cpp`
C++11 aggregate-init regression covering reference members, very large mostly-zero arrays, union designated initializers and padding, nontrivial global aggregate construction, and bulk zero-init via `memset`. Key namespaces are `NonAggregateCopyInAggregateInit`, `NearlyZeroInit`, `PR37560`, `NonTrivialInit`, and `ZeroInit`; the risk is either elementwise code explosion or incorrect aggregate/union memory images.
