# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-variables.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-variables.c`
Purpose: regression for parsing local/global variable names inside x86 address expressions. `t1` and `t2` cover `[base + var + const + scale]` variants and constant folding. Integration role is expression normalization for MS asm memory operands; risk is bad offset math or base/index placement.
