# Research: sources/llvm-project/clang/test/CodeGen/matrix-type-indexing.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/matrix-type-indexing.c`
Purpose: verifies matrix subscript lowering under row-major vs column-major layout. Key symbols/config: `-fmatrix-memory-layout=row-major|column-major`, global `Out`/`gM`, and checks for index arithmetic feeding `extractelement`/`insertelement`; integration role is to lock storage-order-dependent flattening of `[row][col]`; study note is that the same source indexing expression intentionally produces different linearized indices by layout mode.
