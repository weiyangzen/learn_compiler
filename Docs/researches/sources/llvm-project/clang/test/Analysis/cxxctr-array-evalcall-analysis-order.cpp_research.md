# Research: sources/llvm-project/clang/test/Analysis/cxxctr-array-evalcall-analysis-order.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxxctr-array-evalcall-analysis-order.cpp`
Constructor callback-order test for array construction. It ensures element constructors in stack arrays, heap arrays, and multidimensional arrays all emit `PreCall`/`PostCall` `CXXConstructorCall` events, with allocator events preceding heap element construction.
