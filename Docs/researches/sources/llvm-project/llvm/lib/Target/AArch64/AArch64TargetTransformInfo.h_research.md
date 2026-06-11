# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.h

Source group: `group-006422-e5785927173b`
Grouped report: `Docs/researches/groups/group-006422-e5785927173b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.h`

Defines `llvm::AArch64TTIImpl`, the AArch64-specific `TargetTransformInfo` implementation used by LLVM mid-end optimizers to ask target-aware cost/legalization questions. It extends `BasicTTIImplBase<AArch64TTIImpl>` and binds per-function state through `AArch64Subtarget` and `AArch64TargetLowering`, so answers vary with features like NEON, SVE, BF16, endianness, and fixed-length-SVE mode.

Important symbols:
- `AArch64TTIImpl`: main TTI provider for inlining, scalar/vector cost modeling, legality checks, loop unrolling/peeling preferences, reduction/vectorization policy, masked-memory support, and address-cost heuristics.
- `ST` / `TLI`: cached subtarget and lowering hooks; almost every policy decision is feature-gated through `ST`.
- `InlineInverseFeatures`, `getFeatureMask`, `getPriorityMask`, `isMultiversionedFunction`, `areInlineCompatible`, `areTypesABICompatible`: inline/multiversioning and ABI compatibility support.
- Widening-pattern helpers `isBinExtWideningInstruction` and `isSingleExtWideningInstruction`: recognize IR shapes that should map to efficient AArch64 widening ops.
- Legalization helpers such as `isElementTypeLegalForScalableVector`, `isLegalMaskedLoadStore`, `isLegalMaskedCompressStore`, `isLegalMaskedGatherScatter`, `isLegalBroadcastLoad`, `isLegalNTStoreLoad`: encode what vector/masked/non-temporal forms are worth or possible on this target.
- Vectorization/tail-folding policy: `supportsScalableVectors`, `enableScalableVectorization`, `getPreferredTailFoldingStyle`, `preferFixedOverScalableIfEqualCost`, `preferTailFoldingOverEpilogue`, `getMinTripCountTailFoldingThreshold`.
- Cost hooks are broad: immediate costs, intrinsics, casts, memory ops, gathers/scatters, reductions, shuffles, scalarization overhead, address scaling, and interleaved memory ops.

Dependencies visible here are target-local headers (`AArch64.h`, `AArch64Subtarget.h`, `AArch64TargetMachine.h`) plus LLVM analysis/codegen/IR interfaces (`TargetTransformInfo`, `BasicTTIImpl`, `Intrinsic`, `InstructionCost`, `FastMathFlags`, `ScalarEvolution`). Integration role is central: loop vectorizer, SLP vectorizer, InstCombine, inliner, LSR, and other IR optimizers will query this object to decide transformation profitability and legality for AArch64.

Risks and sharp edges:
- Many decisions depend on subtle feature combinations (`hasNEON`, `hasSVE`, `isSVEorStreamingSVEAvailable`, `useSVEForFixedLengthVectors`, `hasBF16`, little-endian checks). Small mistakes here can miscost or incorrectly legalize transforms.
- Some helpers intentionally fall back to base logic (`isLegalNTStore/Load`), so behavior is split between generic and target-specific code.
- Scalable-vector costing uses pessimistic max-`vscale` reasoning in `getMaxNumElements`, which can bias profitability.
- Fixed-vector vs SVE interactions are nuanced; several APIs explicitly scalarize fixed vectors in some SVE configurations.

Study notes:
- Read this header as the contract surface; the real behavior lives in the `.cpp` implementations of these overrides.
- Feature-gated legality methods are the fastest way to understand what AArch64 wants the vectorizers to emit.
- The reduction, shuffle, masked-memory, and non-temporal sections are especially relevant for ABI/binary-shape outcomes because they influence which IR patterns survive into AArch64-specific lowering.
