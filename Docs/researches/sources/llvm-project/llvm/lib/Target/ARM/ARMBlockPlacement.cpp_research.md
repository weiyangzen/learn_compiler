# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMBlockPlacement.cpp

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBlockPlacement.cpp`
- Purpose: machine-function pass that rearranges basic blocks for ARM LOB/WLS loops, specifically to avoid backwards `WhileLoopStart` branches when possible.
- Important symbols: `ARMBlockPlacement` pass uses `ARMBasicBlockUtils`, `MachineLoopInfo`, and a `RevertedWhileLoops` list. Core routines are `findWLSInBlock`, `findWLS`, `fixBackwardsWLS`, `processPostOrderLoops`, `moveBasicBlock`, and `revertWhileToDoLoop`.
- Dependencies/config: enabled only when `ARMSubtarget::hasLOB()` is true. It relies on MVE tail-predication helpers such as `isWhileLoopStart`, `getWhileLoopStartTargetBB`, and `RevertWhileLoopStartLR`, and on `ARMBaseInstrInfo` for branch classification/building.
- Integration role: this pass is a post-ISel/post-loop-analysis CFG layout fixer. It either reorders blocks while preserving CFG semantics or rewrites a WLS into compare/conditional-branch plus DLS form when layout cannot safely make the branch forward.
- Risks/study notes: `moveBasicBlock()` preserves CFG by synthesizing explicit unconditional branches where layout fallthrough used to exist; that is subtle and easy to get wrong if terminator patterns expand. Range/layout correctness also depends on immediately recomputing block numbers and `BBUtils` offsets after edits. The pass only handles a narrow class of loop-branching issues.
