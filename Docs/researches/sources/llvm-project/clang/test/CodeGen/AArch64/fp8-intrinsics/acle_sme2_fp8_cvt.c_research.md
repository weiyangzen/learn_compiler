# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sme2_fp8_cvt.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sme2_fp8_cvt.c`
- Purpose: SME2/SVE FP8 conversion test suite for scalable vectors, including overloaded/non-overloaded ACLE naming modes.
- Important symbols/configuration: macro `SVE_ACLE_FUNC` switches overloaded forms; wrappers cover `svcvt_mf8_*`, `svcvtn_mf8_f32_x4_fpm`, `svcvt{1,2,l1,l2}_{f16,bf16}_mf8_x2_fpm`; all functions are `__arm_streaming`.
- Dependencies: `arm_sve.h`, features `+sme +sme2 +fp8`, mem2reg+instcombine+tailcallelim, both C/C++ and `SVE_OVERLOADED_FORMS` runs.
- Integration role: validates mapping from SVE/SME ACLE FP8 APIs to `llvm.aarch64.sve.fp8.*` intrinsics and confirms FPMR side effects in streaming mode.
- Risks/study notes: return types include scalable tuples like `{ <vscale x 8 x half>, <vscale x 8 x half> }`; study the difference between `cvt`, `cvtn`, `cvt1/2`, and `cvtl1/2`, since backend intrinsic names encode those semantics directly.
