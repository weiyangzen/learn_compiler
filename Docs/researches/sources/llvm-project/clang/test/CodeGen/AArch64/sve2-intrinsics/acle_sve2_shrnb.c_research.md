# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shrnb.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shrnb.c`
- Purpose: Tests `svshrnb*_n_*`, i.e. shift-right-narrow using the bottom half, lowering to `llvm.aarch64.sve.shrnb.*`.
- Important symbols/config: Signed and unsigned ACLE entry points both map to the same `shrnb` IR family; immediates cover minimum and width-sized values (`1/8`, `1/16`, `1/32`).
- Dependencies: `arm_sve.h`, SVE2-enabled Clang, LLVM `shrnb` intrinsics, `FileCheck`.
- Integration role: Confirms ACLE signedness affects typing only here, not the emitted intrinsic name, while lane narrowing shape changes (`i16->i8`, `i32->i16`, `i64->i32`) are preserved.
- Risks: No negative tests for immediate range enforcement; no behavioral distinction between signed/unsigned paths is checked beyond type signatures.
- Study notes: Useful contrast with `shrnt.c`, which adds a destination merge operand and targets the top half.
