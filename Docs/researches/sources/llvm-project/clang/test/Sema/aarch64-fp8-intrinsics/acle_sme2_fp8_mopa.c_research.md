# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_mopa.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_mopa.c`
Purpose: feature-gating test for SME FP8 `svmopa` builtins. Important symbols are `svmopa_za16_mf8_m_fpm` and `svmopa_za32_mf8_m_fpm` in a streaming ZA-mutating function. Role: minimal proof that the two accumulation widths map to different required features (`sme-f8f16` vs `sme-f8f32`).
