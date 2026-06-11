# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mlslt.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mlslt.c`
- Purpose: Top-half widening multiply-subtract coverage for `svmlslt*`.
- Important symbols/configuration: Same `SVE_ACLE_FUNC` abstraction and `RUN` coverage as the other SVE2 widening arithmetic tests.
- Dependencies/integration: Verifies `llvm.aarch64.sve.{smlslt,umlslt,fmlslt}` selection, plus scalar splats and lane immediates for `_n_` and `_lane_` forms.
- Risks/study notes: Best read in parallel with `mlslb.c`; the distinguishing behavior is top-half source selection. File protects against front-end mapping bugs more than backend arithmetic bugs.
