# Research: sources/llvm-project/clang/test/CodeGen/AArch64/ABI-align-packed.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/ABI-align-packed.c`
Purpose: IR-level companion to the previous AArch64 ABI test, checking `alignstack`, by-value coercions, and stores with correct alignments/TBAA. Important symbols are the same struct families plus detailed `CHECK-LABEL` blocks; study note is this file explains the natural vs adjusted alignment rules directly in comments.
