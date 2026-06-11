# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPostLegalizerCombiner.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPostLegalizerCombiner.cpp`
Purpose: GlobalISel machine combiner pass that performs AMDGPU-specific combines after legalization.

Important symbols/configuration:
- `AMDGPUPostLegalizerCombinerImpl` subclasses `Combiner` and mixes generated rules from `AMDGPUGenPostLegalizeGICombiner.inc` with hand-written combines.
- Hand-written pattern families:
  - select+fcmp to `G_AMDGPU_FMIN_LEGACY` / `G_AMDGPU_FMAX_LEGACY`
  - uchar-to-float folding to `G_AMDGPU_CVT_F32_UBYTE0`
  - `rcp(sqrt(x))` / `sqrt(rcp(x))` to `amdgcn_rsq`
  - f16 `fdiv`+sqrt to rsq*mul
  - `cvt_f32_ubyten` shift folding
  - removing redundant `fcanonicalize`
  - sign-extending buffer loads by rewriting load opcode
  - `s_mul_u64` narrowing to pseudo 32-bit signed/unsigned variants based on known bits/sign bits
- Generic fallback: split quarter-rate 64-bit shifts into unmerge-based forms on some targets.

Dependencies/integration:
- Depends on `GISelValueTracking`, optional `MachineDominatorTree`, legalizer info, AMDGPU combiner helper, and generated GI combiner tables.
- Legacy machine-function pass only in this file; registry also includes a dummy entry for GlobalISel pipeline naming.

Risks:
- Many transforms require one-use constraints; profitability/correctness depends on those checks.
- `matchRcpSqrtToRsq` only fires when `FmContract` is present, which is a semantic contract choice.
- `applyCombineSignExtendInReg` mutates the original load in place; any unmodeled side uses would be dangerous, so the one-use gate is important.
- `matchCombine_s_mul_u64` relies on value tracking precision.

Study notes:
- Good file to study how AMDGPU augments generated GI combiner rules with target-specific custom combines.
- `CombinerInfo` disables fixed-point iteration and full DCE for compile-time reasons post-legalization.
