# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_matmul_fp32.c

Source group: `group-005133-7ba6d8dbb841`
Grouped report: `Docs/researches/groups/group-005133-7ba6d8dbb841_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_matmul_fp32.c`
- Purpose: Focused CodeGen test for the FP32 matrix-multiply-accumulate ACLE intrinsic `svmmla_f32`.
- Important symbols/configuration: Requires `+f32mm` in addition to `+sve`; uses `SVE_ACLE_FUNC` to validate both normal and overloaded naming; single function `test_svmmla_f32`.
- Dependencies: `<arm_sve.h>`; LLVM intrinsic `llvm.aarch64.sve.fmmla.nxv4f32.nxv4f32`; `FileCheck`.
- Integration role: Validates that the frontend exposes the f32 matrix-multiply extension only when the feature is enabled and lowers the ACLE call directly to the dedicated `fmmla` intrinsic with three vector operands.
- Risks: Very narrow coverage: only one type and no negative/feature-disabled cases in the visible file; correctness depends on the feature gate `+f32mm` remaining aligned with the intrinsic exposure in `<arm_sve.h>`.
- Study notes: This is the minimal pattern for extension-gated SVE ACLE tests: add the extra target feature in `RUN` lines, then check for a one-to-one intrinsic mapping.
