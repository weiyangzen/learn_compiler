# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmax.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmax.c`
- Purpose/config: Predicated bf16 max coverage under `+sve-b16b16`, with optional SME streaming support and `opt`-normalized IR.
- Important symbols/deps: `MODE_ATTR` and the 3-argument `SVE_ACLE_FUNC` mirror other bf16 files; checks span `_m/_z/_x` and `_n_` scalar forms, lowering to `llvm.aarch64.sve.fmax.*` or `fmax.u.*`.
- Integration/risk/study notes: Main integration value is validating predicate policy lowering for bf16 in both standard SVE and SME streaming contexts. It does not probe NaN-selection semantics beyond choosing `fmax` rather than `fmaxnm`.
