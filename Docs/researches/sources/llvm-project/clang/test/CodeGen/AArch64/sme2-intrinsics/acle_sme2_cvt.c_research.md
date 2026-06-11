# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_cvt.c

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_cvt.c`
- Purpose: tests a broad set of conversion and saturating conversion intrinsics between tupled float/int forms, including narrowing/widening and qcvt families.
- Important symbols/configuration: `SVE_ACLE_FUNC` toggles on `__SVE_OVERLOADED_FORMS`; `RUN` lines cover C/C++ and assembly emission. Most functions are `__arm_streaming`; one widening f16->f32 case additionally uses `__attribute__((target("sme-f16f16")))`.
- Dependencies: `<arm_sme.h>` tuple types like `svfloat32x{2,4}_t`, `svint32x{2,4}_t`, `svuint64x4_t`; LLVM intrinsics include `fcvt.x2`, `bfcvt.x2`, `ucvtf/scvtf.x{2,4}`, `fcvtzu/fcvtzs.x{2,4}`, `sqcvt/uqcvt/sqcvtu.x{2,4}`, and `fcvt.widen.x2`.
- Integration role: covers tuple aggregate lowering for both value-preserving width changes and saturating narrows, including signed-to-unsigned saturating paths and final scalar-vector returns from packed tuple inputs.
- Risks: the conversion space is wide but selective; only certain width combinations are represented, and heavy reliance on exact intrinsic names makes the test sensitive to backend naming churn.
- Study notes: this file is the best reference here for how tuple inputs can collapse into a single narrower vector (`qcvt`, `svcvt_f16`, `svcvt_bf16`) or expand back into tuple outputs (`svcvt_f32_*`, `svcvt_u32_*`, `svcvt_s32_*`).
