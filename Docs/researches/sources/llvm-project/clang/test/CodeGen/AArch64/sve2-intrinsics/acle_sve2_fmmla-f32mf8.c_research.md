# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_fmmla-f32mf8.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_fmmla-f32mf8.c`
Purpose: same FP8 matrix-multiply coverage as the previous file, but for `svfloat32_t` accumulation under `+f8f32mm`. Important symbols/configuration: identical RUN strategy, feature gating, and explicit `fpm_t fpmr` argument; only the accumulator/result type and intrinsic signature differ. Dependencies/integration: checks require `llvm.aarch64.set.fpmr` followed by `llvm.aarch64.sve.fp8.fmmla.nxv4f32`, confirming correct mapping for the higher-precision accumulate path. Risks/study notes: together with the `f16mf8` file, this shows the frontend contract for FP8 FMMLA is “set FPMR, then call typed LLVM intrinsic”; any omission or reordering would be a real codegen bug.
