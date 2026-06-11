# Research: sources/llvm-project/clang/test/CodeGen/vla-4.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vla-4.c`
Purpose: tests that side effects in VLA types used inside `_Atomic`, nested `typeof`, and parameter types are still evaluated. Symbols `f`, `h`, and `t1`-`t3` show calls in declaration contexts; risk is duplicate or elided evaluation of bound expressions.
