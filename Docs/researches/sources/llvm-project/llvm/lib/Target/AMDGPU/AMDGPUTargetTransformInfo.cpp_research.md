# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetTransformInfo.cpp

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetTransformInfo.cpp`
- **Purpose:** Implements AMDGPU/GCN-specific `TargetTransformInfo` heuristics: unrolling, vectorization legality/costing, intrinsic lowering cost models, divergence/uniformity semantics, inlining heuristics, memcpy lowering, shuffle costs, LSR heuristics, and launch-bound reporting.
- **Important symbols/configuration:** `AMDGPUTTIImpl` provides common loop-unroll policy. `GCNTTIImpl` carries most backend-specific cost logic. Hidden knobs tune unroll thresholds, inline heuristics, memcpy unroll factor, and BB caps. Cost helpers like `getFullRateInstrCost`, `get64BitInstrCost`, `getScalingFactorCost`, and divergence predicates (`isSourceOfDivergence`, `isAlwaysUniform`) are central.
- **Dependencies:** Relies heavily on `GCNSubtarget`, `SITargetLowering`, `SIModeRegisterDefaults`, IR pattern matching, `UniformityAnalysis` semantics, and AMDGPU address-space constants. Many decisions depend on subtarget features such as packed FP32, VOP3P, full-rate FP64, prefetch, scale-offset support, and globally addressable scratch.
- **Integration role:** Feeds generic LLVM optimization passes with AMDGPU-aware profitability/legality answers. This directly shapes loop unrolling, vectorization, inlining, memory intrinsic lowering, divergence handling, and address-space simplification.
- **Risks:** The file encodes many microarchitecture heuristics and approximations; stale feature assumptions can silently mis-tune generic optimizations. Divergence/uniformity rules are correctness-sensitive where they inform transforms around control flow and lane semantics. Cost models intentionally “lie” in places to steer vectorizers, so downstream behavior may be non-obvious.
- **Study notes:** Start with `getUnrollingPreferences`, `getArithmeticInstrCost`, `getIntrinsicInstrCost`, `isSourceOfDivergence`, `isAlwaysUniform`, and `areInlineCompatible`. The `CommonTTI` split means some loop heuristics are shared while GCN-specific logic layers on top. Address-space-aware rewrites for intrinsics are concentrated in `collectFlatAddressOperands` and `rewriteIntrinsicWithAddressSpace`.
