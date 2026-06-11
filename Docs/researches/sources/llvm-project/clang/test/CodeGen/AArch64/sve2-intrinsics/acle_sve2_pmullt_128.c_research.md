# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullt_128.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullt_128.c`
- Purpose: 128-bit/top-half polynomial multiply pair coverage for `u64` under SVE AES and SME streaming AES feature sets.
- Important symbols/configuration: Same `STREAMING` macro pattern as `pmullb_128.c`; `RUN` lines swap SVE2 for `+sve-aes` or `+ssve-aes`.
- Dependencies/integration: Confirms lowering to `llvm.aarch64.sve.pmullt.pair.nxv2i64` for vector-vector and scalar-broadcast forms, with the frontend accepting streaming functions when SME is enabled.
- Risks/study notes: This file mainly protects target-feature gating and streaming compatibility for the top-half polynomial path.
