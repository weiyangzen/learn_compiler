# Research: sources/llvm-project/clang/test/Sema/inline-asm-validate-mips.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/inline-asm-validate-mips.c`
Purpose: verifies MIPS `f` asm constraint availability depends on soft-float mode. Important symbols/config: `mips64` triple, alternate `softfloat` verification label, and a single `float` operand case; integration role is target-feature-gated constraint validation; risk/study note: minimal but ABI-relevant.
