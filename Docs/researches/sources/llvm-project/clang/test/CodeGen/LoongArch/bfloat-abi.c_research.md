# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/bfloat-abi.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/bfloat-abi.c`
- Purpose: extensive LoongArch ABI test for `__bf16` in small aggregates on 32-bit and 64-bit targets, showing when results stay scalar/struct-valued, coerce to integer containers, or become `sret`.
- Important symbols/integration: structs `bfloat1`..`bfloat5`, mixed layouts like `floatbfloat*` and `bfloat*float`, functions `h1`..`h5`, `fh*`, `hf`, `h2f`, and target-split `CHECK-LA32/LA64`. Risk/study note: padding/alignment is central; many checks validate loads/stores plus `memcpy`-based coercion, so it is sensitive to layout or ABI threshold changes.
