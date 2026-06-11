# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Float2Int.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Float2Int.h`
Purpose: declares range-driven float-to-int demotion pass. Key symbols: `Float2IntPass`, old-PM glue `runImpl`, analysis helpers (`findRoots`, `calcRange`, `walkBackwards`, `validateAndTransform`, `convert`) and state maps for ranges/equivalence/converted values. Dependencies: `DominatorTree`, `ConstantRange`, `EquivalenceClasses`, `DataLayout`. Integration: transforms losslessly representable FP computations into integer domain. Risks/study notes: correctness depends on conservative range computation and cleanup of partially converted state.
