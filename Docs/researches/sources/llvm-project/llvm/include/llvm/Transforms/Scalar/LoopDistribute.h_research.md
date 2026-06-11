# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopDistribute.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopDistribute.h`
Purpose: declares loop distribution function pass. Key symbols: `LoopDistributePass`, `run`. Dependencies: function PM. Integration: dependence-breaking transform intended to expose vectorizable pieces of a loop. Risks/study notes: distribution can increase code size and CFG complexity; profitability controls are not exposed here.
