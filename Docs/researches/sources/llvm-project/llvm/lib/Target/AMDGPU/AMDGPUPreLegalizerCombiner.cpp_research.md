# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreLegalizerCombiner.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreLegalizerCombiner.cpp`
Purpose: GlobalISel combiner pass that performs AMDGPU-specific combines before legalization.

Important symbols/configuration:
- `AMDGPUPreLegalizerCombinerImpl` parallels the post-legalizer combiner but uses generated `AMDGPUGenPreLegalizeGICombiner.inc` rules and a smaller set of manual combines.
- Main custom pattern: detect `G_TRUNC s16` of a clamped `s64` value implemented as nested `G_SMIN`/`G_SMAX`, then rewrite to a packed i16 convert plus `G_AMDGPU_SMED3`.
- `ClampI64ToI16MatchInfo` captures compare bounds and original source.
- Pass enables GISel CSE and full DCE because this is the first combiner.

Dependencies/integration:
- Requires `TargetPassConfig`, `GISelValueTracking`, `GISelCSEAnalysisWrapperPass`, optional `MachineDominatorTree`, legalizer info, and generated rule tables.

Risks:
- Custom clamp combine is tightly shape-dependent and only covers scalar `s64 -> s16`.
- The transformation assumes the packed convert + `SMED3` sequence is semantically equivalent within the bounded range checks.
- As with the post pass, only one combiner iteration is allowed.

Study notes:
- Compare with the post-legalizer combiner to see how legalization stage changes legality assumptions: pre-legalizer allows illegal ops and uses CSE, post-legalizer does not.
