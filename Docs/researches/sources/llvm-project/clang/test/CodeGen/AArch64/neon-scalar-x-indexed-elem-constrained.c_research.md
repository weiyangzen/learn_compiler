# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-scalar-x-indexed-elem-constrained.c

Source group: `group-005109-ea40950039cd`
Grouped report: `Docs/researches/groups/group-005109-ea40950039cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-scalar-x-indexed-elem-constrained.c`
- Purpose: Strict-FP variant of scalar and single-lane vector indexed-element FMA/FMS Neon intrinsics.
- Important symbols/configuration: paired `RUN` lines with and without `-ffp-exception-behavior=strict`; tests `vfmas_lane_f32`, `vfmad_lane_f64`, `vfmad_laneq_f64`, `vfmss_lane_f32`, and vector-returning `vfma/vfms` lane/laneq forms for `f64`.
- Dependencies: `arm_neon.h`, AArch64 target, `-target-cpu cyclone`; normalization via `opt -passes=mem2reg,sroa`; constrained lowering uses `llvm.experimental.constrained.fma.*`.
- Integration role: Verifies both indexed lane extraction mechanics and the FP semantic switch to constrained intrinsics, including subtract forms implemented as `fneg` plus `fma`.
- Risks/study notes: The file only covers FMA-family operations, but it is valuable because scalar lane forms combine awkward ABI shapes (`<1 x double>`) with strict-FP policy.
