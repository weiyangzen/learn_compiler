# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAtomicOptimizer.cpp

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAtomicOptimizer.cpp`
- Purpose: function pass and new-PM pass that coalesces wavefront atomics into a single atomic per wave when the target address is uniform, reducing contention.
- Important symbols/config:
  - Entry points: `AMDGPUAtomicOptimizer::runOnFunction`, `AMDGPUAtomicOptimizerPass::run`.
  - Candidate collection: `visitAtomicRMWInst`, `visitIntrinsicInst`, `ReplacementInfo`.
  - Scan/reduction builders: `buildReduction`, `buildScan`, `buildShiftRight`, `buildScanIteratively`, `buildNonAtomicBinOp`, `getIdentityValueForAtomicOp`.
  - Rewrite engine: `optimizeAtomic`.
  - Strategy control: `ScanOptions` with DPP vs iterative behavior; pass disables itself for `ScanOptions::None` or single-lane execution.
- Dependencies: `UniformityInfo`, `DomTreeUpdater`, `GCNSubtarget`, AMDGPU intrinsics (`ballot`, `mbcnt`, `update_dpp`, `readlane`, `writelane`, `readfirstlane`, `ps_live`), CFG utilities like `SplitBlockAndInsertIfThen`.
- Integration role: mid-end/IR AMDGPU optimization before instruction selection; rewrites atomics and intrinsics into wave-level cross-lane communication plus one actual atomic.
- Risks:
  - Only certain atomic ops, address spaces, and types are handled.
  - Divergent values require either DPP support or the slower iterative CFG-expanding path.
  - Pixel shaders need helper-lane masking; correctness depends on the inserted control-flow/PHI structure.
  - Floating-point handling has explicit caveats around NaN/sign-preservation and first-lane correction.
- Study notes: compare the DPP path against the iterative path; the pass is mostly about proving uniform address + synthesizing scan/reduction + reconstructing per-lane return values.
