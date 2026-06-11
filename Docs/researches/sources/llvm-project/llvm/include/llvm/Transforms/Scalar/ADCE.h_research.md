# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ADCE.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ADCE.h`
Purpose: declares aggressive dead code elimination under new PM. Key symbols: `ADCEPass`, `run(Function&, FunctionAnalysisManager&)`. Dependencies: function PM. Integration: function-level DCE pass positioned as stronger than basic DCE, especially around loops. Risks/study notes: no options are exposed; behavior is entirely implied by comments and implementation elsewhere.
