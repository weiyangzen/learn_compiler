# Research: sources/llvm-project/clang/test/CodeGen/pragma-pack-1.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-pack-1.c`
Purpose: verifies nested `#pragma pack`, `push/pop`, and `#pragma align=packed` affect inner type layout exactly as expected. Important symbols are `ref`, `S`/`T`/`T2`, `S3`/`T3`/`T32`, `S4`/`T4`, globals `refs`, `ss`, `s3`, `s4`; dependency is Darwin x86_64 layout rules. Integration role: protects struct type construction across local pragma state changes; risk is layout-sensitive and easy to regress with parser/AST packing state.
