# Research: sources/llvm-project/clang/test/Sema/attr-naked.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-naked.c`
Purpose: broad C coverage for `naked` functions, especially the restriction to pure asm-like bodies and the ban on parameter references in inline asm operands. Important cases include subject misuse on variables, bad arguments, non-ASM statements (`return`, declarations, empty statements after asm), and operand references in `t8`/`t9`; integration role is protecting ABI-sensitive naked entry points, with risk concentrated in parsing seemingly-harmless statements that still imply prologue/epilogue needs.
