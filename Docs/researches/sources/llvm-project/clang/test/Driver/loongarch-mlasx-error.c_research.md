# Research: sources/llvm-project/clang/test/Driver/loongarch-mlasx-error.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mlasx-error.c`
Purpose: negative coverage for LASX prerequisites. It checks that LASX requires a 64-bit FPU and also depends on LSX, producing explicit errors when combined with `-msingle-float`, `-msoft-float`, low-width `-mfpu`, or `-mno-lsx`. Integration role: enforces semantic constraints before backend invocation. Risk: message text and prerequisite wording are exact-match sensitive.
