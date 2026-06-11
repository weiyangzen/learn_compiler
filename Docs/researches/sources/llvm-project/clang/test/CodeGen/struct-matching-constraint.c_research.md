# Research: sources/llvm-project/clang/test/CodeGen/struct-matching-constraint.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct-matching-constraint.c`
Purpose: ARM NEON inline-asm constraint test for matching vector operands. Function `b` uses `"=w"` outputs with an input constraint `"0"(luma)` across `vmov.16` and `vtrn.16`, checking that the register class and matching constraint are accepted. Risk is inline-asm operand tying for vector types.
