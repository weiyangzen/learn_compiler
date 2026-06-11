# Research: sources/llvm-project/clang/test/Analysis/cxx-callgraph.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-callgraph.cpp`
Call-graph dump test for C++ defaults and implicit edges. Important symbols are `aaa`, `bbb(int param=aaa())`, `c::c`, `ddd`, and `val2 = ddd()`; it checks the analyzer sees calls from default arguments, constructor initializer lists, and in-class member initializers.
