# Research: sources/llvm-project/clang/test/Sema/invalid-member.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/invalid-member.cpp`
Purpose: crash/recovery regression for invalid class members formed from bad `decltype`, `typeof`, undeclared identifiers, and non-constant template arguments. Important symbols/config: `foo(42)` mismatch, `sizeof(X/Y/Z/T) == 1` static asserts, `ABC<N>`, and note chaining on `N`; integration role is recovery-AST stability and class layout fallback; risk/study note: preserving class completeness enough for `sizeof` is the key behavior.
