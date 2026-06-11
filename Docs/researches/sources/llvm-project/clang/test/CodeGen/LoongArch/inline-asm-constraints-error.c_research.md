# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-constraints-error.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-constraints-error.c`
- Purpose: negative test for LoongArch inline-asm immediate constraint validation.
- Important symbols/integration: functions `test_l`, `test_I`, `test_K` and exact diagnostic ranges for constraints `l`, `I`, `K`. Study note: protects frontend constant-range checking before IR generation.
