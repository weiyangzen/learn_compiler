# Research: sources/llvm-project/clang/test/CodeGen/arm64_vdup.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64_vdup.c`
Purpose: lightweight duplicate-lane/scalar test for a few Neon intrinsics. Important symbols are `test_vdup_lane_s64`, `test_vdup_lane_u64`, and `test_vdupq_n_f16`; checks only require `shufflevector` for lane duplication and repeated `insertelement` for scalar broadcast of `half`. Dependency is `arm_neon.h`. Integration role: coarse confirmation that these builtins expand to vector duplication semantics in IR. Risk/study note: the commented-out `f64` case documents an acknowledged backend gap rather than active coverage.
