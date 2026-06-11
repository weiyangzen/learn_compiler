# Research: sources/llvm-project/clang/test/CXX/drs/cwg98.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg98.cpp`
- Single-issue DR test for control-flow restrictions around `switch`, `try`, and `catch`. It verifies that `case` labels and `goto` targets cannot jump into protected regions whose initialization would be bypassed.
- Labels `#cwg98-try` and `#cwg98-catch` anchor notes explaining why jumps are ill-formed. Integration is straightforward sema checking; the main study point is that exception regions behave like initialized scopes for jump analysis.
