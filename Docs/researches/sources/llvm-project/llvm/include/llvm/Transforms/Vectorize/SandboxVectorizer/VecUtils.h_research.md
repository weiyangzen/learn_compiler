# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/VecUtils.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/VecUtils.h`
- Purpose: convenience utilities for Sandbox Vectorizer type/lane/address computations, pack matching, and unpacking.
- Important symbols: `DenseMapInfo<SmallVector<Value *>>`, `VecUtils::{getNumElements,getElementType,areConsecutive,getNumLanes,getWideType,getCombinedVectorTypeFor,getLowest,getLastPHIOrSelf,tryGetCommonScalarType,getFloorPowerOf2,matchPack,unpack,enumerateLanes}`.
- Dependencies/config: depends on `ScalarEvolution`, `DataLayout`, SandboxIR `Utils`, and LLVM vector/scalar IR types.
- Integration role: shared low-level helpers used across seed collection, legality, pack reuse, and code emission.
- Risks: many helpers assert fixed-width vectors and reject scalable vectors; mixed scalar/vector bundles are supported in some APIs but not all. `matchPack` recognizes only simple canonical insertelement chains.
- Study notes: `getCombinedVectorTypeFor` is notable because it permits heterogeneous integer element sizes by collapsing to the smallest element type and total bit width.
