# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sra.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sra.c`
- Purpose: Tests shift-right-accumulate intrinsics `svsra*_n_*` for signed (`ssra`) and unsigned (`usra`) element types.
- Important symbols/config: Uses `-fclang-abi-compat=latest`; immediates cover low and full-width values (`1` and `8/16/32/64`); signedness changes intrinsic family name (`ssra` vs `usra`).
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `ssra`/`usra` intrinsics, `FileCheck`.
- Integration role: Confirms per-type ACLE spellings select the correct signedness-specific IR op while preserving element width.
- Risks: Boundary immediates are checked, but invalid-immediate rejection is not; no predicate forms in this file.
- Study notes: Compare with `sri.c`; both are shift-insert/accumulate style ops, but `sra` uses signed/unsigned arithmetic right-shift accumulate families.
