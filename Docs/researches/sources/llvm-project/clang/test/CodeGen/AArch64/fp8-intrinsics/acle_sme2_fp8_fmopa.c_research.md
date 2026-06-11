# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sme2_fp8_fmopa.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sme2_fp8_fmopa.c`
- Purpose: tests SME FP8 matrix outer-product accumulate builtins targeting ZA16 and ZA32 tiles.
- Important symbols/configuration: `svmopa_za16_mf8_m` and `svmopa_za32_mf8_m`; calls pass literal tile indices `1` and `3`; functions are `__arm_streaming __arm_inout("za")`.
- Dependencies: `arm_sme.h`, features `+sme +sme-f8f16 +sme-f8f32`, tail-call optimized IR, with optional `SVE_OVERLOADED_FORMS`.
- Integration role: covers stateful SME builtin lowering to `llvm.aarch64.sme.fp8.fmopa.za16/za32` plus required FPMR programming and ZA clobber/inout annotation handling.
- Risks/study notes: ZA state annotations are part of the ABI contract here; useful study point is how predicate operands (`svbool_t`) and FP8 scalable vectors combine in streaming SME calls.
