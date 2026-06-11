# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/NewGVN.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/NewGVN.h`
Purpose: declares the newer GVN pass interface. Key symbols: `NewGVNPass`, `run(Function&, AnalysisManager<Function>&)`. Dependencies: function PM. Integration: alternative GVN implementation with deliberately small public surface. Risks/study notes: header provides no tuning knobs, so pipeline-level choice between classic GVN and NewGVN is the main visible control.
