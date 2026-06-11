# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_fmmla-f16mf8.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_fmmla-f16mf8.c`
Purpose: tests FP8 matrix-multiply-accumulate ACLE support producing `svfloat16_t` accumulators from `svmfloat8_t` inputs under `+f8f16mm`. Important symbols/configuration: RUN lines pipe LLVM through `opt -passes=mem2reg,tailcallelim` to stabilize checks; wrappers use a three-fragment `SVE_ACLE_FUNC`; the API takes an explicit `fpm_t fpmr`. Dependencies/integration: lowering must emit `llvm.aarch64.set.fpmr` before `llvm.aarch64.sve.fp8.fmmla.nxv8f16`, showing that FP8 behavior depends on the FP mode register as an explicit codegen side effect. Risks/study notes: this file is ABI-relevant because the extra `fpmr` argument is not part of the arithmetic intrinsic itself but must still be sequenced correctly before the call.
