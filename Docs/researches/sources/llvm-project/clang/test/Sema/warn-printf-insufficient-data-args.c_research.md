# Research: sources/llvm-project/clang/test/Sema/warn-printf-insufficient-data-args.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-printf-insufficient-data-args.c`
Very small toggle test for format-argument-count diagnostics. One run expects `%i %i` with one integer argument to warn; another disables that warning class and expects silence. This primarily validates warning-option plumbing.
