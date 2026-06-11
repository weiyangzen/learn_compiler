# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/__fp16-convert.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/__fp16-convert.c`
- Purpose: validates scalar conversions between global `__fp16` and `short` on LoongArch via `half -> float -> i16` and inverse `i16 -> float -> half`.
- Important symbols/integration: globals `y`, `z`; functions `bar1` and `bar2`; IR uses `fpext/fptosi` and `sitofp/fptrunc`. Study note: this is a focused frontend type-conversion test, not ABI classification.
