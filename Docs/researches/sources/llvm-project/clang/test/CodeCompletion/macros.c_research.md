# Research: sources/llvm-project/clang/test/CodeCompletion/macros.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/macros.c`
Comprehensive macro-completion regression using the `macros.h` fixture, both textually included and precompiled into a PCH. It tests ordinary member-name completion inside `IDENTITY(color)`, switch-case macro suggestions, and `#ifdef` macro-name completion, including undefined/dead macro history behavior.
