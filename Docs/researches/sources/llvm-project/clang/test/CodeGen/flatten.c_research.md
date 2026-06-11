# Research: sources/llvm-project/clang/test/CodeGen/flatten.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/flatten.c`
Purpose: checks `__attribute__((flatten))` inlines eligible callees but still respects `noinline`. Symbols `f`, `ni`, `g`, `h`; integration role is attribute-driven inlining policy reflected in IR.
