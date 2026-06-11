# Research: sources/llvm-project/clang/test/Analysis/new-ctor-inlined.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-ctor-inlined.cpp`
Purpose: verifies full inlining of a user-defined global `operator new` plus constructors. Important symbols are `conjure`, `exit`, inline `operator new`, nested `new` in `Sp`, POD initialization cases, and trivial copy construction. Integration role: prove that allocation symbols remain live and field bindings survive through the inlined allocator and constructor pipeline.
