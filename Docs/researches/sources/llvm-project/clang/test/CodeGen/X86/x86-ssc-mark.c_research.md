# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-ssc-mark.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-ssc-mark.c`
Purpose: Verify `__SSC_MARK` expands to the expected inline-asm byte sequence and preserves `ebx/rbx`. Important symbols/config: `ssc_mark`, X86/X64 assembly checks, explicit save/restore of base pointer register before `.byte 100,103,144`. Dependencies/integration: `<immintrin.h>`; backend asm emission only. Risks/study notes: sensitive to exact register choices and calling-convention constraints, especially EBX use on 32-bit.
