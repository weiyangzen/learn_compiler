# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_cvt.c

Source group: `group-005105-63819c5586e2`
Grouped report: `Docs/researches/groups/group-005105-63819c5586e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_cvt.c`
- Purpose: Verifies FP8-to-`bf16`/`f16` conversion intrinsics for SVE/SME-visible ACLE entry points: `svcvt1`, `svcvt2`, `svcvtlt1`, `svcvtlt2`.
- Important symbols/configuration: Header selection is conditional on `__ARM_FEATURE_SME`; `STREAMING` expands to `__arm_streaming` only under SME. `SVE_ACLE_FUNC` builds either overloaded or fully suffixed names. Each wrapper takes `svmfloat8_t` plus `fpm_t`.
- Dependencies and IR contract: Every checked function must first call `@llvm.aarch64.set.fpmr(i64)` and then the expected FP8 conversion intrinsic such as `@llvm.aarch64.sve.fp8.cvt1.nxv8f16` or `.nxv8bf16`. That makes `fpm_t` materially part of lowering, not dead API surface.
- Integration role: This bridges ACLE naming, target-feature gating, and FP mode register setup for SVE/SME FP8 conversions. It also checks C++ mangling for these entry points.
- Risks: The file defines `SVE_ACLE_FUNC` under `#ifdef SVE_OVERLOADED_FORMS`, but the RUN lines use `-DSME_OVERLOADED_FORMS`; visible mismatch means the overloaded-name path may not actually be exercised in those runs. The RUN feature mix also alternates between SVE and SME across C/C++ invocations, so reading failures requires care.
- Study notes: The `1/2` and `lt1/lt2` suffixes map directly to distinct LLVM intrinsics; this file is useful for understanding how FP8 conversion families are named and where `fpm_t` is consumed.
