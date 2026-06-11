# Research: sources/llvm-project/llvm/lib/Analysis/VectorUtils.cpp

Source group: `group-006262-a59f8f66afc3`
Grouped report: `Docs/researches/groups/group-006262-a59f8f66afc3_research.md`

## `sources/llvm-project/llvm/lib/Analysis/VectorUtils.cpp`
- Purpose: central LLVM vectorization utility implementation for intrinsic classification, shuffle-mask analysis/transforms, scalar/vector element reasoning, metadata propagation, bitwidth shrinking, and interleaved memory-access grouping.
- Important symbols: `isTriviallyVectorizable`, `isVectorIntrinsicWithScalarOpAtArg`, `isVectorIntrinsicWithOverloadTypeAtArg`, `findScalarElement`, `getSplatValue`, `isSplatValue`, shuffle helpers such as `widenShuffleMaskElts`/`scaleShuffleMaskElts`, `computeMinimumValueSizes`, metadata helpers `uniteAccessGroups`/`propagateMetadata`, and `InterleavedAccessInfo::{collectConstStrideAccesses, analyzeInterleaving, invalidateGroupsRequiringScalarEpilogue}`.
- Configuration and policy: `MaxInterleaveGroupFactor` is a hidden `cl::opt` limiting interleave factor; many routines hard-code intrinsic IDs and metadata kinds, so behavior is table/switch driven rather than inferred.
- Dependencies: deep coupling to LLVM IR and analysis layers (`DemandedBits`, `LoopInfo`, `ScalarEvolution`, `TargetTransformInfo`, pattern matching, memory metadata APIs); interleaving logic depends on pointer-stride/SCEV reasoning and dependence collection done elsewhere.
- Integration role: supplies reusable legality/canonicalization logic for loop and SLP vectorizers, especially around when scalar IR can be widened, how shuffles can be normalized/rescaled, how vectorized instructions keep safe metadata, and when strided loads/stores can become interleaved groups.
- Risks: large switch lists for intrinsics are easy to get out of sync with new LLVM intrinsics; many helpers assume fixed-width vectors or bounded recursion; `computeMinimumValueSizes` intentionally bails out on several IR shapes; interleaving legality is sensitive to dependence, wraparound, predication, and scalar-epilogue constraints.
- Study notes: read in clusters rather than top-to-bottom: intrinsic-shape predicates, scalar/splat extraction, shuffle algebra, demanded-bits shrink analysis, metadata merging, then interleaved-access analysis; the interleaving code comments document the intended code-motion safety model and are as important as the implementation.
