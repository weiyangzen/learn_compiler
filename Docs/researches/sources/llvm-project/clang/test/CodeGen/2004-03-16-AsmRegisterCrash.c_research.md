# Research: sources/llvm-project/clang/test/CodeGen/2004-03-16-AsmRegisterCrash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-03-16-AsmRegisterCrash.c`
Purpose: checks explicit asm register variables compile on ARM and x86_64. Key symbol is `register int X __asm__("r1"/"ebx");`; integration is target-specific register variable handling.
