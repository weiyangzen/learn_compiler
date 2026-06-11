# Research: sources/llvm-project/clang/test/CodeGen/2002-09-19-StarInLabel.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-09-19-StarInLabel.c`
Purpose: regression for asm-renamed entry-point-like function names. Important symbols are `start`, `_start`, `__start` with `__asm__` labels; integration role is symbol naming, not control flow.
