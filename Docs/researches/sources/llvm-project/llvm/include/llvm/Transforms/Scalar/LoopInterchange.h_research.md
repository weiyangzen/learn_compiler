# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopInterchange.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopInterchange.h`
Purpose: declares loop interchange as a loop-nest pass. Key symbols: `LoopInterchangePass`, `run(LoopNest&, ...)`. Dependencies: loop analysis manager. Integration: loop-nest reordering transform; scheduling in nest mode is important. Risks/study notes: no visible options; profitability/legality likely target/data-layout dependent.
