# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-align.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-align.c`
Purpose: platform-sensitive `align` rewrite test. On Darwin, `align 8/16/128/256` must become `.align 3/4/7/8`; on Windows it must stay byte-based. Integration role is target-aware asm directive translation; risk is cross-platform misalignment in emitted assembly.
