# Research: sources/llvm-project/clang/test/Analysis/dtor-array.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/dtor-array.cpp`
Extensive destructor-inlining suite for arrays. It checks reverse destruction order, destructor execution through automatic storage, `delete[]`, member arrays, multidimensional arrays, zero-length arrays, symbolic extents, and several historical crash patterns involving `unique_ptr`, loops in dtors, and unknown delete[] operands.
