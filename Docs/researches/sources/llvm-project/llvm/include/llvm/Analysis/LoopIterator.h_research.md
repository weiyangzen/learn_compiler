# Research: sources/llvm-project/llvm/include/llvm/Analysis/LoopIterator.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopIterator.h`
- Purpose: ordered traversal helpers for blocks inside a loop body.
- Important symbols: `LoopBodyTraits`; `LoopBlocksDFS` storing postorder/RPO numbers; `LoopBlocksRPO`; `LoopBlocksTraversal`.
- Dependencies: `PostOrderIterator`, `LoopInfo`, CFG successor iteration, dense maps.
- Integration role: gives passes a reusable DFS/postorder/reverse-postorder over loop-contained basic blocks, including ill-formed loops whose backedge was removed.
- Risks: traversal includes subloop blocks; it is not a “current loop only, excluding nested loops” iterator. Correctness depends on `LoopInfo` containment rather than pure CFG shape.
- Study notes: `LoopBodyTraits` excludes the header on child traversal, thereby naturally omitting backedges.
