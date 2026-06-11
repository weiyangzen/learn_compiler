# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/Local.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Local.h`
- Purpose: dense collection of local simplification, DCE, CFG cleanup, debug-info salvage, metadata merge, stack demotion, alignment inference, and assorted helper utilities.
- Important symbols/config: constant-folding/DCE (`ConstantFoldTerminator`, `isInstructionTriviallyDead`, recursive delete helpers), CFG transforms (`MergeBasicBlockIntoOnlyPred`, `TryToSimplifyUncondBranchFromEmptyBlock`, `simplifyCFG`, `FlattenCFG`, `foldBranchToCommonDest`), SSA-to-stack demotion (`DemoteRegToStack`, `DemotePHIToStack`), alignment APIs, invoke/call rewrites, debug lowering/salvage/replace utilities, reachability cleanup, metadata combiners, sanitizer/libcall helpers, operand-replace predicates, `inferAttributesFromOthers`, and `OverflowTracking`.
- Dependencies/integration: ties together `DomTreeUpdater`, `MemorySSAUpdater`, `AssumptionCache`, `TargetLibraryInfo`, `TargetTransformInfo`, `DIBuilder`, debug record APIs, `SimplifyCFGOptions`, and many IR classes.
- Risks/study notes: this is a cornerstone utility header with correctness-sensitive routines across many subsystems; several APIs require caller-supplied analyses for cache/tree consistency, and debug-info preservation functions have strict dominance/use-before-def constraints.
