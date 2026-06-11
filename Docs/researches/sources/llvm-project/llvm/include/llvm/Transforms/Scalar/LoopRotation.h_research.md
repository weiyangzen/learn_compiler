# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopRotation.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopRotation.h`
Purpose: declares loop rotation with explicit policy flags. Key symbols: `LoopRotatePass(bool EnableHeaderDuplication, bool PrepareForLTO, bool CheckExitCount)`, `printPipeline`. Dependencies: loop analysis manager. Integration: canonical loop-shape transform with LTO-aware and profitability/safety knobs. Risks/study notes: constructor flags directly control structural aggressiveness.
