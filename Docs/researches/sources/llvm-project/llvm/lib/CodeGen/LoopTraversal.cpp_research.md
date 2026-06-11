# Research: sources/llvm-project/llvm/lib/CodeGen/LoopTraversal.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LoopTraversal.cpp`
- Purpose: compute an “optimal” traversal order of machine basic blocks for loop-related processing, based on reverse postorder plus completion tracking of incoming predecessors.
- Important symbols/configuration: `LoopTraversal::traverse`, `isBlockDone`, `MBBInfos`, `TraversedMBBInfo`.
- Dependencies: only `MachineFunction` CFG structure and `ReversePostOrderTraversal`.
- Integration role: utility that emits an ordered list of `(block, primary, done)` traversal records, presumably for passes that want predecessor-completion-aware scheduling over loop CFGs.
- Risks: correctness relies on block numbering and predecessor counts. Dead predecessors are handled by a second cleanup pass over RPO, so clients should expect some blocks to appear as non-primary finalized entries.
- Study notes: the meaning of “done” is encoded entirely by `PrimaryCompleted`, `IncomingCompleted`, `PrimaryIncoming`, and `IncomingProcessed`; the data structure is more important than the algorithmic surface.
