# Research: sources/llvm-project/clang/test/SemaCXX/pragma-init_seg.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pragma-init_seg.cpp`
MS extension pragma test for `#pragma init_seg`, including malformed forms, Apple non-support warning, and interaction with thread-local initialization. It also checks `_declspec(thread)` initializer constant-expression rules with a C++11 note about `thread_local`. Integration is pragma parsing plus Microsoft TLS semantics.
