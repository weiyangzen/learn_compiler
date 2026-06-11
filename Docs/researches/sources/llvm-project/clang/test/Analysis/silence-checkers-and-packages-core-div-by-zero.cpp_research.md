# Research: sources/llvm-project/clang/test/Analysis/silence-checkers-and-packages-core-div-by-zero.cpp

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/silence-checkers-and-packages-core-div-by-zero.cpp`
Purpose: narrower suppression test showing `silence-checkers=core.DivideZero` silences only that checker, not `core.NullDereference`. Important symbols are the same two probe functions as above. Integration role is per-checker suppression precision.
