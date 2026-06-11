# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_minnmv.c

Source group: `group-005134-53a5cc52091e`
Grouped report: `Docs/researches/groups/group-005134-53a5cc52091e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_minnmv.c`
- Purpose: reduction test for floating-point min-number intrinsics `svminnmv_*`.
- Important symbols/config:
  - Same predicate/overload macro setup as other reduction tests.
  - Covers only `f16/f32/f64` scalar-result reductions.
- Dependencies:
  - `arm_sve.h`.
  - LLVM intrinsics `llvm.aarch64.sve.fminnmv.*`.
- Integration role: protects the vector-to-scalar NaN-number minimum reduction path.
- Risks:
  - Narrow API surface; any bugs outside reduction forms are caught elsewhere or not at all.
  - Like `maxnmv`, this mainly checks name/signature/lowering shape.
- Study notes:
  - The key distinction from `maxv/minv` style tests is the `nm` family, which preserves number semantics around NaNs.
  - Predicate conversion is part of the contract for non-8-lane predicate widths.
