# Research: sources/llvm-project/clang/test/CodeGen/2007-04-13-InlineAsmStruct2.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-04-13-InlineAsmStruct2.c`
Purpose: checks passing a struct as an inline-asm input operand produces a call to asm. Key symbol is `__asm__ volatile("foo %0\n" :: "r"(bar));`.
