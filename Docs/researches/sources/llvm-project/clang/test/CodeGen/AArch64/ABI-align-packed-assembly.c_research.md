# Research: sources/llvm-project/clang/test/CodeGen/AArch64/ABI-align-packed-assembly.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/ABI-align-packed-assembly.c`
Purpose: assembly-level AArch64 ABI test for stack alignment/copy placement of packed, aligned, and pragma-packed structs containing NEON vectors. Important symbols are the six struct variants, paired named/variadic functions, `init`, and stack load/store pattern checks like `ldr q1, [sp, #16]` vs `ldur q1, [sp, #8]`; integration is backend-visible ABI layout.
