# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-static-variable.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-static-variable.c`
Purpose: ensures a static variable referenced only from MS asm is still materialized. `arr` must remain an internal global because `t1` uses it through a `*m` constraint. Integration role is liveness/operand binding around frontend asm; risk is dead-stripping a referenced symbol.
