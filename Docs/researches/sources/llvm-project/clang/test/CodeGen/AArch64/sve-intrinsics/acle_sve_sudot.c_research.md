# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sudot.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sudot.c`
- Purpose: tests `svsudot*` mixed-sign dot-product intrinsics requiring SVE plus `+i8mm`.
- Important symbols/config: `RUN` lines add `-target-feature +i8mm`; functions cover plain, scalar-broadcast (`_n_`), and lane-indexed `svsudot_lane_*` forms; `MODE_ATTR` again enables SME streaming decoration when applicable.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.usdot.nxv4i32` and `llvm.aarch64.sve.sudot.lane.nxv4i32`.
- Integration role: validates ACLE front-end selection for i8 matrix-multiply-related dot products and checks immediate lane arguments are embedded directly in IR.
- Risks: lane coverage is only for immediates `0..3`, so this file locks in accepted encodings but does not probe out-of-range diagnostics. As with similar tests, checks are brittle to intrinsic renaming or operand canonicalization.
- Study notes: plain `svsudot_s32` lowers to `usdot` with signed/unsigned lane interpretation encoded by intrinsic choice; `_n_` form broadcasts a scalar unsigned byte with `insertelement` + `shufflevector`; lane forms encode the lane as an `i32` immediate.
