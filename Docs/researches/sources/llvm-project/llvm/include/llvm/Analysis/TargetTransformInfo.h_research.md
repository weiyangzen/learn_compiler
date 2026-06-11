# Research: sources/llvm-project/llvm/include/llvm/Analysis/TargetTransformInfo.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TargetTransformInfo.h`
- **Purpose:** Declares LLVM’s main IR-to-target query interface. Mid-end passes use `TargetTransformInfo` (`TTI`) to ask about costs, legality, vectorization, unrolling, address spaces, intrinsics, inlining, hardware loops, reductions, and ABI-sensitive lowering behavior.
- **Important symbols/configuration:** `MemIntrinsicInfo`, `HardwareLoopInfo`, `MemIntrinsicCostAttributes`, `IntrinsicCostAttributes`, `TailFoldingStyle`, `TailFoldingInfo`, `TargetCostKind`, `TargetCostConstants`, `PointersChainInfo`, `UnrollingPreferences`, `PeelingPreferences`, `MemCmpExpansionOptions`, `VectorInstrContext`, `CastContextHint`, `ShuffleKind`, `OperandValueInfo`, `RegisterKind`, `CacheLevel`, `MemIndexedMode`, `VPLegalization`. `TargetIRAnalysis` is the new-PM analysis wrapper; `TargetTransformInfoWrapperPass` is the legacy immutable pass wrapper.
- **Dependencies:** Pulls in IR classes, loop/vectorization analysis types, `InstructionCost`, `KnownBits`, branch probability, atomic ordering, pass-manager support, and target library hooks.
- **Integration role:** This header is the contract that target backends satisfy and optimization passes consume. It centralizes policy for inlining, loop transforms, memory op legality, address-space reasoning, scalable/fixed vector strategy, and VP legalization.
- **Risks:** Extremely wide interface surface; targets can diverge substantially from defaults, so callers must not assume generic behavior. Many queries are target- and context-sensitive, and misuse can cause wrong profitability decisions rather than immediate correctness failures. Legacy and new pass-manager entry points both exist, so analysis plumbing matters.
- **Study notes:** Read this as the canonical list of “what the optimizer may ask the backend.” The enums and helper attribute structs are the stable vocabulary; most real behavior lives in target-specific implementations or the impl base in the companion header.
