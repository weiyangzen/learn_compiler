# Research: sources/llvm-project/clang/test/Analysis/cxxnewexpr-callback.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxxnewexpr-callback.cpp`
Tests `new`/`delete` callback ordering with and without allocator inlining. Custom global `operator new/delete` wrap `std::malloc/free`, and the file checks `NewAllocator`, constructor, and `CXXNewExpr` events line up differently depending on `c++-allocator-inlining`.
