# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfadd.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfadd.c`
- Purpose/config: Tests bf16 addition ACLE forms in the SVE2.1/SME-enabled area, using `+sve-b16b16` and optional SME/SME2; IR is normalized through `opt mem2reg,instcombine,tailcallelim`.
- Important symbols/deps: `MODE_ATTR` expands to `__arm_streaming` when `__ARM_FEATURE_SME` is set, ensuring the same builtin works in streaming mode. `SVE_ACLE_FUNC` here has 3 arguments, and checks cover `_m/_z/_x` plus scalar `_n_` forms lowering to `llvm.aarch64.sve.fadd.*` or `fadd.u.*`.
- Integration/risk/study notes: This file tests both bf16 arithmetic lowering and SME streaming-mode compatibility. The `_x` path’s `.u` intrinsic variant and scalar splat formation are notable codegen details; no exception/NaN behavior is exercised.
