# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-3.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-3.cpp`
Purpose: same allocation-failure path as the previous file, but this time no suitable global `::operator new(size_t, nothrow_t)` exists. The test expects the more specific lookup failure diagnostic naming `f`. Integration role is fallback operator-new lookup diagnostics.
