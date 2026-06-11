# Research: sources/llvm-project/clang/test/Sema/expr-comma.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/expr-comma.c`
C89 counterpart to `expr-comma-c99.c`, with different expectations for comma-expression decay unless the operand is an lvalue. The same symbols `A/B/W/X/Y/Z` capture the pre-C99 rule split. Study note: useful paired reading with the C99 file because only the language mode changes.
