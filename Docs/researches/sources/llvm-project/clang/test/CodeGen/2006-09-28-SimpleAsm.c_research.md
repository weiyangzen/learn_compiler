# Research: sources/llvm-project/clang/test/CodeGen/2006-09-28-SimpleAsm.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-09-28-SimpleAsm.c`
Purpose: checks extended and non-extended inline asm string escaping in emitted IR. Important symbols are two `asm volatile` blocks with `%`, `%%`, and `%=` usage; integration is asm string canonicalization.
