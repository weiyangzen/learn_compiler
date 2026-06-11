# Research: sources/llvm-project/clang/test/Sema/warn-unused-value.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-value.c`
Broad suite for unused-expression diagnostics: comma operator left operands, bare lvalues, casts, dereferences, labels, conditional expressions used only for effects, and unevaluated contexts with side effects (`sizeof`, `_Generic`, `_Alignof`). It intentionally preserves cases where assignments within `&&` / `||` are meaningful and should not warn. Study note: this file also checks VLA side-effect exceptions and macro-driven generic selection behavior.
