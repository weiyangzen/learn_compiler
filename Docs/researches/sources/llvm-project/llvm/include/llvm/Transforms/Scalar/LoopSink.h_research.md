# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopSink.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopSink.h`
Purpose: declares profile-guided sinking of loop-invariant code into loops. Key symbols: `LoopSinkPass`, `run(Function&, ...)`. Dependencies: function PM. Integration: separate from loop pipeline by design because it intentionally sacrifices invariance to reduce expected execution frequency. Risks/study notes: comments make scheduling important: it should run after mainstream loop optimization, not before.
