# Research: sources/llvm-project/clang/test/CodeGen/X86/ms_fmul.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms_fmul.c`
Purpose: regression test for MS inline asm memory-operand parsing using explicit size information. Important symbols are aligned `static_const_table` and naked function `foo` containing `fmul qword ptr [static_const_table + 0x00f0 +edx]`. Integration role: ensures the parser uses `qword ptr` to disambiguate operand size when a global plus register appears in the address expression. Risk/study note: the emitted asm string preserving displacement formatting is the key signal.
