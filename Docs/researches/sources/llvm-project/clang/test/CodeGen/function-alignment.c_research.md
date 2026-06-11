# Research: sources/llvm-project/clang/test/CodeGen/function-alignment.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/function-alignment.c`
Purpose: tests interaction between global `-function-alignment` and explicit per-function `__aligned__` attributes. Symbols are `f` and `g`, with checks showing `f` adopts 16/32-byte alignment from cc1 flags while `g` remains fixed at 64. Dependencies are function attribute precedence rules in IR emission. Risk is command-line alignment overriding an explicit source attribute.
