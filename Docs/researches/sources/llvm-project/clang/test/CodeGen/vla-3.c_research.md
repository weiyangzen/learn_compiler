# Research: sources/llvm-project/clang/test/CodeGen/vla-3.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vla-3.c`
Purpose: another aligned-VLA regression, this time with `char` arrays and additional unaligned locals. `vlaalign` is the only symbol; risk is frontends mishandling alignment when VLA sizes are arithmetic expressions.
