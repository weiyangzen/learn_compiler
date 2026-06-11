# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/BasicBlockUtils.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/BasicBlockUtils.h`
- Purpose: large utility surface for CFG surgery, block deletion/merging/splitting, PHI maintenance, and conditional-control-flow synthesis.
- Important symbols/config: deletion helpers (`DeleteDeadBlock[s]`, `EliminateUnreachableBlocks`), merge/split helpers (`MergeBlockIntoPredecessor`, `SplitCriticalEdge`, `SplitBlock*`, `SplitEdge`, `SplitCallBrEdge`), PHI/debug helpers, `CriticalEdgeSplittingOptions` builder flags, and control-flow insertion helpers (`SplitBlockAndInsertIfThen*`, loop builders, lane iteration).
- Dependencies/integration: heavily coupled to `DominatorTree`/`DomTreeUpdater`, `LoopInfo`, `MemorySSAUpdater`, `MemoryDependenceResults`, `PostDominatorTree`, `CycleInfo`, BPI/BFI, and EH constructs.
- Risks/study notes: many APIs mutate IR and multiple analyses simultaneously; several overloads are marked deprecated in favor of `DomTreeUpdater`; comments call out invalid cases like splitting critical edges from `IndirectBrInst`, and preserving LCSSA/loop-simplify is conditional on option settings.
