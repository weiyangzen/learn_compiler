# Research: sources/llvm-project/clang/test/CodeGen/unreachable-ret.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unreachable-ret.c`
Purpose: ensures calls to a declared `noreturn` function terminate IR with `unreachable`, even in non-void functions. Symbols `f1`, `f2`, and `abort` are minimal; risk is stray return paths surviving CFG cleanup.
