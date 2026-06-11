# Research: sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolutionNormalization.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolutionNormalization.h`
Purpose: declares helpers to normalize/denormalize `SCEV` expressions around post-increment loop uses so analyses can reason about one induction variable form instead of separate pre/post forms. Important symbols: `PostIncLoopSet`, `NormalizePredTy`, `normalizeForPostIncUse`, `normalizeForPostIncUseIf`, `denormalizeForPostIncUse`; `CheckInvertible` explicitly allows failure via `nullptr` when normalization cannot be inverted. Dependencies are only forward-declared `Loop`/`ScalarEvolution`/`SCEV*` plus `SmallPtrSet` and `function_ref`, so this is a thin interface layer for ScalarEvolution clients. Risk/study note: correctness depends on loop-set selection and invertibility handling; callers must treat `nullptr` as a real semantic failure, not a cache miss.
