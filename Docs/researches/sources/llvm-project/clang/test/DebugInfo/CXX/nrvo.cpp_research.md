# Research: sources/llvm-project/clang/test/DebugInfo/CXX/nrvo.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/nrvo.cpp`
Checks debug variable placement for named return value optimization: with elision, the user variable is described through the return slot with `DW_OP_deref`; without elision, it has an ordinary local alloca. It integrates optimization-sensitive storage decisions with variable location expressions, and it is a good study case for how NRVO changes debugger-visible storage.
