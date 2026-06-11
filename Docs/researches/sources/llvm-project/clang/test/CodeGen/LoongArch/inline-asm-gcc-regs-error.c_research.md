# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-gcc-regs-error.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-gcc-regs-error.c`
- Purpose: negative test for invalid GCC register-variable names on LoongArch.
- Important symbols/integration: bad names `$r32`, `$f32`, `$foo` and expected diagnostics. Study note: this covers frontend register-name validation, not inline-asm operand lowering.
