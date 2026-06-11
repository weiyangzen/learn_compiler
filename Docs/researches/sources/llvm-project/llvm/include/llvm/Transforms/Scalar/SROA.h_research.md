# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SROA.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SROA.h`
Purpose: declares scalar replacement of aggregates. Key symbols: `SROAOptions` enum, `SROAPass(SROAOptions PreserveCFG)`, `printPipeline`, `run`. Dependencies: function PM. Integration: major canonicalization/SSA-forming pass with explicit choice whether CFG may be modified. Risks/study notes: `PreserveCFG` is a strong contract and affects how aggressively the pass can rewrite.
