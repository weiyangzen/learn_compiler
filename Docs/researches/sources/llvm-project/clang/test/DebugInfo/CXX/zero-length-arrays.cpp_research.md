# Research: sources/llvm-project/clang/test/DebugInfo/CXX/zero-length-arrays.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/zero-length-arrays.cpp`
Checks zero-length array members are represented as unsized arrays with `DISubrange(count: -1)` and no fixed `size`. It is layout/debug convergence coverage for a GNU extension-like construct.
