# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mullb.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mullb.c`
- Purpose: Bottom-half widening multiply coverage for `svmullb*`, including vector-vector, scalar-splat, and lane forms.
- Important symbols/configuration: Standard `SVE_ACLE_FUNC` macro; `RUN` lines cover overloaded forms and C++ mangling.
- Dependencies/integration: Lowers to `llvm.aarch64.sve.{smullb,umullb}`. `_n_` forms show scalar broadcast IR; `_lane_` forms pass lane immediates to `.lane` intrinsics.
- Risks/study notes: This is a core reference for how widening integer multiplies are represented in LLVM IR. Compare directly with `mullt.c` for top-half selection and with `mlalb/mlslb` for accumulate/subtract variants.
