# Research: sources/llvm-project/clang/test/Sema/invalid-cast.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/invalid-cast.cpp`
Purpose: crash regression involving template instantiation over array members. Important symbols/config: template `X<T>`, `X<int[1]>`, and out-of-bounds `x0.array[17]`; integration role is parser/AST stability rather than diagnostics; risk/study note: `expected-no-diagnostics` means the bug was an assertion, not a semantic rejection.
