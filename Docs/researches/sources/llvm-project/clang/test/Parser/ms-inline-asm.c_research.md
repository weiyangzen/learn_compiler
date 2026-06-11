# Research: sources/llvm-project/clang/test/Parser/ms-inline-asm.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ms-inline-asm.c`
- Purpose: broad Microsoft inline asm parsing coverage.
- Key details: tests single-line and block asm, macros, segment references, nested asm blocks, comments, label lookup, invalid tokens, `offset`, bit-field operands, and a final malformed nested asm recovery case.
- Integration/risk/study notes: this is one of the more complete asm parser tests; key risks are tokenization differences from normal C and operand semantic validation.
