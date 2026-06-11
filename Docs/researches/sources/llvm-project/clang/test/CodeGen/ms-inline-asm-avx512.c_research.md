# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-avx512.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-avx512.c`
Purpose: tests AVX-512 syntax acceptance in MS asm blocks. `t1` and `t2` cover `zmm` regs and mask syntax, while `ignore_fe_size` checks that frontend variable size does not incorrectly constrain bracketed memory operands or broadcasts. Risk is parser rejection or wrong operand sizing.
