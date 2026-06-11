# Research: sources/llvm-project/clang/test/CodeGen/2007-04-11-InlineAsmStruct.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-04-11-InlineAsmStruct.c`
Purpose: checks aggregate outputs from inline asm are accepted. Key symbol is `struct V bar; __asm__ volatile("foo %0\n" : "=r"(bar));`; risk is register constraint coercion for aggregates.
