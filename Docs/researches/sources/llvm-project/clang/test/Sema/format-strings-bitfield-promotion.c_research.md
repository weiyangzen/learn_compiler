# Research: sources/llvm-project/clang/test/Sema/format-strings-bitfield-promotion.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-bitfield-promotion.c`
C test for bit-field integral promotions affecting format checking. `struct bitfields` with `long`/`unsigned long` bit-fields is printed via `%ld/%lu`, and warnings confirm promotion to `int`/`unsigned int` in C. ABI relevance is promotion semantics at variadic call boundaries.
