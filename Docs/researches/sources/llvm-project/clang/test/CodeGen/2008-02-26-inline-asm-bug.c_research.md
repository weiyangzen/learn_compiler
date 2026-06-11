# Research: sources/llvm-project/clang/test/CodeGen/2008-02-26-inline-asm-bug.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-02-26-inline-asm-bug.c`
Purpose: checks inline asm operand numbering emits `$0,$1` style assembly text after IR->asm path. Key code is `asm("%0,%1": "=r" (d1) : "r" (d2));`.
