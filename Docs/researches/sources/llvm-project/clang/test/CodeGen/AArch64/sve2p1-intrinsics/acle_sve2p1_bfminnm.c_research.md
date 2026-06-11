# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfminnm.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfminnm.c`
- Purpose/config: Numeric-minimum bf16 companion to `bfmin`, again checked in both standard SVE and SME streaming contexts.
- Important symbols/deps: `FileCheck` expects `llvm.aarch64.sve.fminnm.*` / `fminnm.u.*`; the file includes `_m/_z/_x` and scalar `_n_` coverage using the same `MODE_ATTR` and `SVE_ACLE_FUNC` pattern.
- Integration/risk/study notes: This file’s value is preserving correct front-end routing to the `nm` intrinsic family. It does not cover diagnostics, invalid scalar types, or runtime NaN corner cases.
