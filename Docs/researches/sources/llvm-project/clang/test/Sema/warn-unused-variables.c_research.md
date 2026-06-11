# Research: sources/llvm-project/clang/test/Sema/warn-unused-variables.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-variables.c`
Basic local unused-variable regression with attributes, `sizeof` use, cleanup attributes, and block expressions. It also protects against bogus unused warnings when parsing already-failing expressions (`Y` undeclared). This is a smaller foundational test beneath the larger unused-value and unused-but-set suites.
