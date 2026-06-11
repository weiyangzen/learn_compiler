# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-EVEN.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-EVEN.c`
Purpose: checks that MS `EVEN` in asm blocks rewrites to assembler `.even`. `t1` emits raw `.byte` directives followed by `EVEN`. Integration role is pseudo-op normalization; risk is dialect-specific directive loss.
