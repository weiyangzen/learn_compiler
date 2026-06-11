# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SeparateConstOffsetFromGEP.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SeparateConstOffsetFromGEP.h`
Purpose: declares pass separating constant offsets from GEPs. Key symbols: `SeparateConstOffsetFromGEPPass(bool LowerGEP)`, stored `LowerGEP`, `printPipeline`, `run`. Dependencies: function PM. Integration: address-calculation canonicalization to improve CSE/target addressing. Risks/study notes: optional `LowerGEP` changes how aggressively GEP structure is broken down.
