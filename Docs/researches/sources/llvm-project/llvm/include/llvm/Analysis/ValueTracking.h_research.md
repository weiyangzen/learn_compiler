# Research: sources/llvm-project/llvm/include/llvm/Analysis/ValueTracking.h

Source group: `group-006164-ff27f231a1ab`
Grouped report: `Docs/researches/groups/group-006164-ff27f231a1ab_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ValueTracking.h`
- Declares LLVM’s main value-reasoning surface for optimization passes: known bits/ranges, FP class facts, pointer provenance, overflow, poison/undef propagation, select/min-max idioms, recurrence detection, and control-flow implication.
- Key configuration/constants are `MaxAnalysisRecursionDepth` and `MaxLookupSearchDepth`; many APIs also take `SimplifyQuery`, `DataLayout`, `AssumptionCache`, `DominatorTree`, `TargetLibraryInfo`, and optional context instructions for flow-sensitive reasoning.
- Important symbol clusters:
  - Integer/pointer facts: `computeKnownBits`, `MaskedValueIsZero`, `ComputeNumSignBits`, `ComputeMaxSignificantBits`, `computeConstantRange*`.
  - FP facts: `computeKnownFPClass`, `cannotBeNegativeZero`, `isKnownNeverNaN`, `computeKnownFPSignBit`, `isKnownIntegral`.
  - Pointer/object analysis: `GetPointerBaseWithConstantOffset`, `getUnderlyingObject[s]`, `getArgumentAliasingToReturnedPointer`, `findAllocaForValue`, string/constant-array helpers.
  - Safety/UB: `isSafeToSpeculativelyExecute*`, `mayHaveNonDefUseDependency`, `mustTriggerUB`, `programUndefinedIf*`, `isGuaranteedNotToBe*`.
  - Pattern matching: `matchSelectPattern`, min/max helpers, simple recurrence matchers, implied-condition helpers.
- Dependencies are broad across LLVM IR analysis infrastructure and this header is a hub for InstCombine, GVN, vectorization, codegen legality, and other transforms that need fast semantic proofs.
- Risks: many predicates are context-sensitive and easy to misuse if `SQ`/`DT`/`CxtI` are inconsistent; recursive reasoning is intentionally depth-limited; poison vs undef vs UB are separated carefully; pointer aliasing helpers explicitly are not replacement-equivalence APIs.
- Study notes: read this header by domain rather than top-to-bottom. The most reusable entry points are `computeKnownBits`, `computeKnownFPClass`, `getUnderlyingObject[s]`, `isSafeToSpeculativelyExecute`, and the select/min-max matchers.
