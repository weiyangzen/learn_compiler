# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfclamp.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfclamp.c`
- Purpose/config: Minimal unpredicated bf16 clamp test for SVE2.1 with `+sve2 +sve2p1 +sve-b16b16`.
- Important symbols/deps: Single function `test_svclamp_bf16` uses `SVE_ACLE_FUNC` and expects direct lowering to `llvm.aarch64.sve.fclamp.nxv8bf16`.
- Integration/risk/study notes: This is a narrow smoke test for the builtin-to-intrinsic mapping, with no predication, scalar, or SME streaming cases. Because coverage is tiny, regressions in alternate spellings or lane forms would need separate tests.
