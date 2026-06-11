# Research: sources/llvm-project/clang/test/Sema/implicit-builtin-redecl.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/implicit-builtin-redecl.c`
Purpose: regression cases for redeclaring builtin names and shadowing GNU builtins like `index`. Important symbols/config: static `malloc`, incompatible `calloc`, local/global `index`, and typedef `rindex`; integration role is declaration-merging behavior around builtin-known identifiers; risk/study note: this sits between normal redeclaration logic and builtin-special-casing.
