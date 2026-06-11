# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullb_128.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullb_128.c`
- Purpose: Specialized 128-bit polynomial multiply-low pair coverage for `u64`, including streaming-SME compatibility.
- Important symbols/configuration: `RUN` lines use `+sve-aes` or `+sme +ssve-aes` instead of `+sve2`; `STREAMING` expands to `__arm_streaming` only under `__ARM_FEATURE_SME`.
- Dependencies/integration: Verifies `svpmullb_pair_u64` and scalar form lower to `llvm.aarch64.sve.pmullb.pair.nxv2i64`, independent of whether the function is compiled in SVE or SME streaming mode.
- Risks/study notes: This file guards feature gating and function attribute interaction more than type coverage. The visible distinction from the non-`_128` file is target-feature selection and the streaming annotation.
