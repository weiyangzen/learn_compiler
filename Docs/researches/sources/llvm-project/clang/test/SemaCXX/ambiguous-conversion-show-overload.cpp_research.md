# Research: sources/llvm-project/clang/test/SemaCXX/ambiguous-conversion-show-overload.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ambiguous-conversion-show-overload.cpp`
Purpose: tests diagnostic truncation under `-fshow-overloads=best` for ambiguous converting constructors. `S` has many pointer constructors, and two calls to `f(0)` verify full candidate emission on first occurrence and summarized omission on the second. Integration role is user-facing diagnostics policy, not semantics alone.
