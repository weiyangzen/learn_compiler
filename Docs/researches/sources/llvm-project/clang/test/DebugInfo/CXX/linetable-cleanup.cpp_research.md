# Research: sources/llvm-project/clang/test/DebugInfo/CXX/linetable-cleanup.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-cleanup.cpp`
Checks that EH cleanup code and merged `ret` instructions still carry useful line information in functions with destructors and early returns. The core dependency is Apple/x86_64 limited debug info with no column info, and the risk is cleanup-generated instructions being attributed to synthetic or stale lines rather than the user-visible `return`/block-closing locations.
