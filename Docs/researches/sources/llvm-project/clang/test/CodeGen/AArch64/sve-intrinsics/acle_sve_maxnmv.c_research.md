# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_maxnmv.c

Source group: `group-005134-53a5cc52091e`
Grouped report: `Docs/researches/groups/group-005134-53a5cc52091e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_maxnmv.c`
- Purpose: verifies lowering of floating-point horizontal max-number reductions `svmaxnmv_*`.
- Important symbols/config:
  - Same `MODE_ATTR` and overloaded-form macro pattern.
  - Tests only reduction forms for `f16/f32/f64`; no `_z/_m/_x` or `_n_` because reductions take one vector plus predicate.
- Dependencies:
  - `arm_sve.h`.
  - LLVM intrinsics `llvm.aarch64.sve.fmaxnmv.*`.
  - C/C++ and overloaded/non-overloaded compile modes.
- Integration role: protects the scalar-result reduction path, which differs materially from elementwise vector max-number lowering.
- Risks:
  - Narrow scope: only floating reduction intrinsics.
  - Predicate narrowing remains part of the contract for `f16/f32/f64`; mistakes there would affect reduction correctness.
- Study notes:
  - Result type is scalar (`float16_t/float32_t/float64_t`), unlike vector-returning `maxnm`.
  - The test pattern is minimal: predicate conversion where needed, direct call to `fmaxnmv`, return scalar.
