# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineBranchProbabilityInfo.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineBranchProbabilityInfo.h`
- Purpose: machine-level branch-probability analysis over MBB successor edges.
- Important API: `getEdgeProbability` by successor block or index, `isEdgeHot`, `printEdgeProbability`; wrapper analysis/legacy pass are lightweight because probabilities are stored on `MachineBasicBlock` successors.
- Dependencies/integration: built on `MachineBasicBlock` successor/probability metadata; consumed by frequency analysis and layout passes.
- Risks/study notes: header notes default weight heuristics can be awkward when mixing known and unknown successor weights; probability quality depends on upstream CFG annotation.
