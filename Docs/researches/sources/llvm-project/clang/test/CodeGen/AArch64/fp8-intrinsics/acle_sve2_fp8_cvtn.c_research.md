# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_cvtn.c

Source group: `group-005105-63819c5586e2`
Grouped report: `Docs/researches/groups/group-005105-63819c5586e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_cvtn.c`
- Purpose: Tests narrowing conversions from `bf16/f16/f32` tuples into FP8 (`svmfloat8_t`) via `svcvtn`, `svcvtnb`, and `svcvtnt`.
- Important symbols/configuration: Same conditional `arm_sme.h`/`arm_sve.h`, `SVE_ACLE_FUNC`, and `STREAMING` pattern as the previous file. Inputs are tuple types like `svbfloat16x2_t`, `svfloat16x2_t`, and `svfloat32x2_t`; `svcvtnt` additionally takes an existing FP8 destination vector.
- Dependencies and IR contract: Checks require `@llvm.aarch64.set.fpmr` followed by one of `@llvm.aarch64.sve.fp8.cvtn.*`, `cvtnb.*`, or `cvtnt.*`. Tuple inputs are passed as coerced aggregate pieces, so this file also exercises frontend tuple ABI handling.
- Integration role: Complements the `cvt` tests by covering the reverse direction into FP8 and the “bottom/top” style split APIs used with `f32` pairs.
- Risks: Same visible macro-name inconsistency as `cvt.c`: RUN lines define `SVE_OVERLOADED_FORMS` in some places but also mix SVE/SME features asymmetrically across language modes. Since checks are tightly bound to exact intrinsic names, backend intrinsic renames would break many cases at once.
- Study notes: `svcvtn_*` consumes two half-width vectors and returns one packed FP8 vector; `svcvtnt_*` differs by updating an existing FP8 destination, which is reflected directly in the LLVM intrinsic signature.
