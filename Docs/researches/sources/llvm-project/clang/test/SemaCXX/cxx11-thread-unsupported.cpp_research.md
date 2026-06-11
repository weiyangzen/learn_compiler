# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-thread-unsupported.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-thread-unsupported.cpp`
Purpose: target-availability diagnostic for `thread_local`. Important setup is macOS 10.6 triple, where thread-local storage is unsupported. Dependencies are target feature gating rather than language semantics. Integration role: prevents silently accepting `thread_local` on unsupported deployment targets. Study note: this is a pure target-constraint regression.
