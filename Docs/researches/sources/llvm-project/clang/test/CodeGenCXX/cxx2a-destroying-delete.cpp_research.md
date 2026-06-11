# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2a-destroying-delete.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-destroying-delete.cpp`
Purpose: exhaustive coverage of C++20 destroying delete, including class/global delete, virtual dtors, base adjustments, aligned+sized destroying delete, constructor-failure cleanup, and deep MS ABI differences. Important symbols are classes `A`..`K`, `G/H/I`, `delete_*` helpers, and ABI/version prefixes `CLANG21/22`; checks assert whether destructor or delete is responsible for teardown and what adjusted pointer/size/alignment is passed. Risk: among the most ABI-fragile tests in this subset because it mixes delete selection, inheritance layout, and target-specific deleting-dtor conventions.
