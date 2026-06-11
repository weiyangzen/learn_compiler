# Research: sources/llvm-project/clang/test/Sema/warn-missing-braces.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-missing-braces.c`
Single-case test for `-Wmissing-braces` on a 2D array initializer written as a flat list. Expected behavior is two brace-suggestion warnings, matching nested aggregate structure. This is a focused syntax-warning regression.
