# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_fmmla-f32f16.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_fmmla-f32f16.c`
- Purpose: Verifies `svmmla_f32_f16` lowers to the SVE matrix multiply-accumulate intrinsic for FP32 accumulation from FP16 inputs.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2)` handles overloaded vs explicit names; RUN lines require `+sve` and `+sve-f16f32mm`; `REQUIRES: aarch64-registered-target`.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.fmmla.nxv4f32.nxv8f16`.
- Integration role: Ensures the frontend exposes the ACLE op only when the feature bit is enabled and emits the direct target intrinsic in both C and C++.
- Risks: Narrow scope, but feature-gating is critical here; missing or incorrect target-feature plumbing would silently invalidate the test’s premise.
- Study notes: Useful as a minimal example of extension-specific ACLE coverage with a single intrinsic and no predicate handling.
