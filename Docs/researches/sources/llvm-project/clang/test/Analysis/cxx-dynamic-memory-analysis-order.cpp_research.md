# Research: sources/llvm-project/clang/test/Analysis/cxx-dynamic-memory-analysis-order.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-dynamic-memory-analysis-order.cpp`
Analysis-order contract test for `new`/`delete` in many C++20 forms. It enables `debug.AnalysisOrder` hooks and checks exact ordering and call-classification for allocator/deallocator calls versus plain function calls for sized, aligned, and `nothrow` operator overloads.
