# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMTargetTransformInfo.cpp

Source group: `group-006486-81d24947d922`
Grouped report: `Docs/researches/groups/group-006486-81d24947d922_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetTransformInfo.cpp`
- Purpose: ARM’s `TargetTransformInfo` implementation body. It answers LLVM mid-end profitability/legality queries for ARM/Thumb/NEON/MVE, drives InstCombine simplifications for ARM intrinsics, and steers loop/vectorization/unrolling/hardware-loop decisions using `ARMSubtarget` capabilities.
- Important symbols/configuration:
  - Global `cl::opt`s gate behavior: `EnableMaskedLoadStores`, `DisableLowOverheadLoops`, `AllowWLSLoops`, `UseWidenGlobalArrays`, `ArmForceUnrollThreshold`, plus external flags such as `EnableTailPredication`, `EnableMaskedGatherScatters`, `MVEMaxSupportedInterleaveFactor`.
  - `simplifyNeonVld1` folds `llvm.arm.neon.vld1` to a normal aligned load when alignment is constant/power-of-two.
  - `areInlineCompatible` compares caller/callee subtarget feature bitsets, enforcing exact match outside `InlineFeaturesAllowed` and subset match inside it; debug logging prints differing bit indices.
  - Large cost-model entry points: `getIntImmCost*`, `getCastInstrCost`, `getVectorInstrCost`, `getCmpSelInstrCost`, `getShuffleCost`, `getArithmeticInstrCost`, `getMemoryOpCost`, reduction cost APIs, masked/gather/scatter/interleave cost APIs.
  - Loop transforms: `isHardwareLoopProfitable`, `preferTailFoldingOverEpilogue`, `getPreferredTailFoldingStyle`, `getUnrollingPreferences`, `preferInLoopReduction`, `preferPredicatedReductionSelect`.
  - Misc ARM-specific hooks: `isLoweredToCall`, `maybeLoweredToCall`, `getScalingFactorCost`, `isProfitableToSinkOperands`, `getNumBytesToPadGlobalArray`.
- Dependencies:
  - Heavy use of LLVM IR/analysis/codegen utilities: `InstCombiner`, `PatternMatch`, `LoopVectorizationLegality`, `ScalarEvolution`, `KnownBits`, `TargetLowering`, `CostTable`, `LoopUtils`, `Local.h`.
  - ARM-specific dependencies are central: `ARMSubtarget`, `ARMAddressingModes`, ARM intrinsics IDs, and subtarget feature queries like `hasMVEIntegerOps()`, `hasNEON()`, `hasLOB()`, `hasDSP()`, `isThumb2()`.
- Integration role:
  - Feeds profitability/legality information to InstCombine, LoopVectorizer, hardware-loop formation, masked intrinsic lowering, interleaved access vectorization, unroller, and code-size heuristics.
  - Bridges IR-level patterns to ARM instruction selection assumptions, e.g. recognizing saturating min/max patterns, cheap widening/narrowing loads/stores, gather/scatter forms, and MVE tail predication constraints.
- Risks:
  - Many heuristics are architecture- and test-derived rather than mechanically proven; comments explicitly note workarounds for poor cost modeling and legalization gaps.
  - Behavior depends on multiple global hidden flags, so tuning/debugging can vary by command-line configuration.
  - Some legality/profitability paths are intentionally conservative or incomplete: masked gathers/scatters, FP tail predication, larger-than-legal vectors, library-call detection, and scalarization costs.
  - Feature interactions are dense; changing subtarget predicates or legalization behavior can silently invalidate cost tables and transform assumptions.
- Study notes:
  - Read top-down by responsibility: intrinsic combines, scalar immediates, casts/vectors/memory, reductions, call-lowering checks, loop/hardware-loop/tail-predication logic, then unrolling/sinking/global-padding helpers.
  - MVE-specific logic is the dominant theme: vector cost scaling, masked memory legality, tail folding, reductions, and gather/scatter modeling.
  - Many “free” or discounted costs encode intended combine patterns rather than literal instruction counts; cross-check with codegen tests when modifying.
