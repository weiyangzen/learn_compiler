# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_fp8.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_fp8.c`
- Purpose: tests FP8 MOP4 accumulate lowering, including the explicit floating-point mode register path.
- Important symbols/config: `SME_ACLE_FUNC` has 5-way concatenation to include `_fpm`; RUN lines require `+sme-f8f32 +sme-f8f16 +sme-mop4`. Every wrapper takes `fpm_t fpmr`.
- Dependencies: `<arm_sme.h>`, FP8 vector types such as `svmfloat8_t`, the special intrinsic `llvm.aarch64.set.fpmr`, and FP8 SME intrinsics `llvm.aarch64.sme.fp8.fmop4a.*`.
- Integration role: validates that frontend lowering emits an `fpmr` write before the FP8 MOP4 intrinsic, and that all four operand shapes (`1x1`, `1x2`, `2x1`, `2x2`) work for both `za16` and `za32`.
- Risks: this file is sensitive to ordering; if `set.fpmr` moves or folds incorrectly, semantics change. Coverage is only for `mop4a`, not `mop4s`, so subtract-mode FP8 must be tested elsewhere.
- Study notes: unlike the other MOP4 tests, the distinctive ABI detail here is side-effectful register state setup rather than just argument coercion.
