# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TailDuplicator.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TailDuplicator.h`
- Purpose: utility implementing the actual tail-duplication transformation used by passes and machine block placement.
- Important symbols: `TailDuplicator::initMF`, `tailDuplicateBlocks`, `shouldTailDuplicate`, `canTailDuplicate`, `tailDuplicateAndUpdate`, plus SSA maintenance state `SSAUpdateVRs` and `SSAUpdateVals`.
- Dependencies: target instruction/register info, branch probability info, profile summary, `MBFIWrapper`, machine register info, and machine CFG structures.
- Integration role: duplicates small tail blocks into predecessors, updates PHIs/SSA/copies/successors, and can remove dead blocks. Supports layout-sensitive and preregalloc-sensitive heuristics.
- Risks: correctness hinges on SSA updates and PHI rewrites (`processPHI`, `duplicateInstruction`, `updateSuccessorsPHIs`). Heuristic knobs like `TailDupSize`, `LayoutMode`, and `PreRegAlloc` materially change legality/profitability.
- Study note: the public API makes the pass a thin wrapper; most meaningful behavior is in this helper.
