# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-2.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-2.c`
Purpose: same feature, focused on array subscript access inside both struct member arrays and union member arrays. `test` verifies a struct access, then array index `2`, then union access, then nested array index `2` for `arg->c[2]`. Integration role: covers array-of-scalars lowering under preserve-access-index. Risk/study note: both array intrinsics carry a dimension operand and chosen index.
