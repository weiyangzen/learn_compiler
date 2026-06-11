# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Reg2Mem.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Reg2Mem.h`
Purpose: declares register-to-memory demotion pass. Key symbols: `RegToMemPass`, `run`. Dependencies: function PM. Integration: inverse-style utility relative to mem2reg, useful for CFG hacking/debugging/transforms that prefer allocas. Risks/study notes: intentionally de-optimizing; pipeline placement should be limited.
