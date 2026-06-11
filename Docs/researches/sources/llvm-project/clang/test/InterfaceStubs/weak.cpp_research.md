# Research: sources/llvm-project/clang/test/InterfaceStubs/weak.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/weak.cpp`
Purpose: verifies weak function metadata is preserved in interface stubs. Important symbols: `weakFunc` with `__attribute__((weak))` and `strongFunc`. Integration: compares IFS `Weak: true` against object symbols. Risk/study: good canonical weak-symbol fixture.
