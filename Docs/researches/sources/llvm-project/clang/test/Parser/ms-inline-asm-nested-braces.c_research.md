# Research: sources/llvm-project/clang/test/Parser/ms-inline-asm-nested-braces.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ms-inline-asm-nested-braces.c`
- Purpose: error recovery for nested braces inside Microsoft inline asm blocks.
- Key details: intentionally unterminated nested asm braces in `t_fail` should produce matching-note diagnostics.
- Integration/risk/study notes: bracket matching in asm mode is the only concern.
