# Research: sources/llvm-project/clang/test/Preprocessor/systemz_asm_flag_output.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/systemz_asm_flag_output.c`
Purpose: verifies that SystemZ exposes `__GCC_ASM_FLAG_OUTPUTS__`. It runs on both `systemz` and `s390x` spellings. Integration role is target capability exposure for inline asm constraints. Study note: tiny target-feature macro test, analogous to x86’s version below.
