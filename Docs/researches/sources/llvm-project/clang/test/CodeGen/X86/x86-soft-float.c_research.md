# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-soft-float.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-soft-float.c`
Purpose: Check how soft-float ABI changes i386 parameter passing under `-mregparm 3`. Important symbols/config: `f1(float)`; hard-float expects plain `float`, soft-float expects `float inreg`. Dependencies/integration: single signature-level ABI test. Risks/study notes: tiny but useful distinction between register calling convention and FP ABI lowering.
