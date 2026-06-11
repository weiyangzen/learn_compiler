# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pmov_to_pred.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pmov_to_pred.c`
- Purpose: validates `svpmov_lane_*` and `svpmov_*` ACLE forms that convert vector lanes into predicates.
- Important symbols/config: `SVE_ACLE_FUNC` abstracts overloaded vs non-overloaded names; `ATTR` switches among plain, `__arm_streaming`, and `__arm_streaming_compatible`; tests cover signed/unsigned 8/16/32/64-bit element types.
- Dependencies: `arm_sve.h`; intrinsics such as `llvm.aarch64.sve.pmov.to.pred.lane.*`, `...lane.zero.*`, and `llvm.aarch64.sve.convert.to.svbool.*`.
- Integration role: checks that Clang picks the element-width-specific predicate intrinsic and inserts `svbool` widening conversions for narrower predicate widths.
- Risks: immediate lane constants are hardcoded and only a few representative indices are exercised; no negative tests for invalid lanes or type mismatches.
- Study notes: contrast `_lane` with non-lane zero forms; 8-bit returns directly as `<vscale x 16 x i1>`, while larger widths require explicit conversion back to canonical `svbool_t`.
