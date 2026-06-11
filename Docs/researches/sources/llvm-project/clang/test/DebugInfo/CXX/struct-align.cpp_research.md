# Research: sources/llvm-project/clang/test/DebugInfo/CXX/struct-align.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/struct-align.cpp`
Checks DWARF5 `align` emission on struct types under combinations of `aligned`, `packed`, and `#pragma pack`. It is layout/debug convergence coverage: source alignment semantics must survive into `DICompositeType.align`.
