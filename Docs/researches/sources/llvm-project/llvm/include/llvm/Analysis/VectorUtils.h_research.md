# Research: sources/llvm-project/llvm/include/llvm/Analysis/VectorUtils.h

Source group: `group-006164-ff27f231a1ab`
Grouped report: `Docs/researches/groups/group-006164-ff27f231a1ab_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/VectorUtils.h`
- Declares vectorizer support utilities: scalar-to-vector call mapping, intrinsic vectorization queries, shuffle/mask/splat helpers, metadata propagation, minimum-value-size analysis, and interleaved-memory analysis.
- `VFDatabase` is the front-end for vector-call lookup. It inspects `vector-function-abi-variant` metadata via `VFABI::getVectorVariantNames` and `tryDemangleForVFABI`, caches `VFInfo` mappings per `CallInst`, and exposes `getVectorizedFunction()` / `hasMaskedVariant()`.
- Utility APIs fall into clear groups:
  - Intrinsic classification: `isTriviallyVectorizable`, `isVectorIntrinsicWithScalarOpAtArg`, `getVectorIntrinsicIDForCall`, interleave/deinterleave intrinsic helpers.
  - Vector/shuffle reasoning: `getSplatValue`, `isSplatValue`, shuffle scaling/widening/narrowing, slide-pair detection, demanded-element propagation.
  - Codegen construction helpers: `createInterleaveMask`, `createStrideMask`, `createSequentialMask`, `concatenateVectors`, mask predicates.
  - Metadata/value-size helpers: `computeMinimumValueSizes`, `uniteAccessGroups`, `intersectAccessGroups`, `propagateMetadata`.
- `InterleaveGroup<InstTy>` models one stride-based load/store family with factor, direction, alignment, sparse membership, and insertion position. `InterleavedAccessInfo` drives loop analysis using `PredicatedScalarEvolution`, `LoopAccessInfo`, dominance, and dependence data.
- Integration role is directly in loop/vectorization pipelines and legality/profitability reasoning for vector code generation.
- Risks: `VFDatabase` asserts that mapped vector functions exist in the module; interleave grouping uses raw ownership and explicit invalidation; legality depends on valid dependence info and predication assumptions; shuffle scaling APIs assume exact width relationships.
- Study notes: the highest-value reads are `VFDatabase`, `InterleaveGroup`, and `InterleavedAccessInfo`; the rest are focused, reusable helpers around masks, shuffles, and metadata.
