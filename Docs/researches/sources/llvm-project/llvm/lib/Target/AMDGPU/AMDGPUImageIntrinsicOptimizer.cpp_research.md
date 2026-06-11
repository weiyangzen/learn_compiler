# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUImageIntrinsicOptimizer.cpp

Source group: `group-006435-12be25d07fe5`
Grouped report: `Docs/researches/groups/group-006435-12be25d07fe5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUImageIntrinsicOptimizer.cpp`
- Purpose: `FunctionPass`/new-PM pass that merges multiple scalar `llvm.amdgcn.image.load.{2dmsaa,2darraymsaa}` calls into fewer `image_msaa_load` calls on GFX11+, reducing intrinsic count and address/data transfers when profitable.
- Important symbols:
  - `AMDGPUImageIntrinsicOptimizer` and `imageIntrinsicOptimizerImpl` drive legacy/new pass entrypoints.
  - `collectMergeableInsts` scans straight-line instruction regions, stopping at side effects/barriers.
  - `addInstToMergeableList` groups loads by intrinsic ID, return type, identical operands except fragment/sample ID, and sample IDs in the same 4-sample group (`frag_id / 4`).
  - `optimizeSection` checks signature validity, computes profitability from `dmask`, D16 state, load count, and transfer counts, then creates replacement `image_msaa_load_*` intrinsics plus `extractelement`/`insertelement` rebuilds.
- Dependencies/configuration:
  - Relies on `AMDGPU::ImageDimIntrinsicInfo` metadata for operand indexes.
  - Gated on `TargetMachine`, `GCNSubtarget`, `AMDGPU::isGFX11Plus`, and `!ST.hasMSAALoadDstSelBug()`.
  - Early module scan avoids work unless relevant intrinsics exist.
- Integration role: mid-level IR optimization before instruction selection; preserves semantics by only merging constant-fragment loads within side-effect-free basic-block slices.
- Risks:
  - Profitability heuristic is simple and intentionally permissive; comments note possible register-pressure regressions.
  - Merge grouping requires pointer-equality on most operands, so equivalent-but-not-identical values are missed.
  - Rebuild logic assumes valid intrinsic signatures and constant fragment IDs; malformed IR is ignored rather than repaired.
- Study notes:
  - `dmask` popcount determines how many replacement MSAA loads are emitted.
  - For single-channel loads it extracts one vector element; for multi-channel loads it builds a vector by taking the same sample lane from each new MSAA load.
  - The pass only merges within basic-block subsections separated by any side-effecting instruction.
