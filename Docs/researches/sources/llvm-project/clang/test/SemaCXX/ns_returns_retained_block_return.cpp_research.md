# Research: sources/llvm-project/clang/test/SemaCXX/ns_returns_retained_block_return.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ns_returns_retained_block_return.cpp`
Objective-C / blocks interop test: a C++ member function returning a block may be annotated `ns_returns_retained` without diagnostics, both inline and out-of-line. The code is intentionally minimal; integration is attribute propagation over block return types.
