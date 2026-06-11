# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mullt.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mullt.c`
- Purpose: Top-half widening multiply coverage for `svmullt*`.
- Important symbols/configuration: Same test matrix as `mullb.c`; requires `+sve +sve2`.
- Dependencies/integration: Verifies `llvm.aarch64.sve.{smullt,umullt}` selection for vector, `_n_`, and `_lane_` forms.
- Risks/study notes: The important distinction from `mullb.c` is the `t` intrinsic family. These files together are a clean map of bottom/top widening multiply frontend lowering.
