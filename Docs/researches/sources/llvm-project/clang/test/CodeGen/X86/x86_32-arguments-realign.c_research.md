# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-realign.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-realign.c`
Purpose: Verify byval realignment when an i386 Darwin struct contains `long double`. Important symbols/config: `struct s0 { long double a; }`, `f0`, external `f0_g0`. Dependencies/integration: checks memcpy from byval align 4 source into align 16 local before use. Risks/study notes: captures frontend compensation for caller/callee stack alignment mismatch.
