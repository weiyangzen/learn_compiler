# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sli.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sli.c`
- Purpose: Tests SVE2 `svsli*_n_*` bitwise shift-left-insert intrinsics for all integer widths and signed/unsigned type aliases.
- Important symbols/config: `RUN` lines add `-fclang-abi-compat=latest`; immediates cover `0` and max bit index per width (`7/15/31/63`); all variants lower to `llvm.aarch64.sve.sli.*`.
- Dependencies: `arm_sve.h`, ABI-compat mode, SVE2 target features, LLVM `sli` intrinsics.
- Integration role: Validates type-specific ACLE overloads all map to the same per-lane-width IR family, independent of signedness.
- Risks: No predicate handling here, so only unpredicated lowering is covered; ABI flag matters if surrounding calling/lowering rules change.
- Study notes: This file is a good reference for “signed/unsigned share identical IR opcodes” cases.
