# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-operand-modifiers.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-operand-modifiers.c`
- Purpose: verifies LoongArch operand modifier `%z` handling in inline asm templates.
- Important symbols/integration: `test_z_zero` and `test_z_nonzero`, with asm template `add.w %0, %1, %z2` and constraint `"ri"`. Study note: the interesting part is operand-printing behavior, not arithmetic semantics.
