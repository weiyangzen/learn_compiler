# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MakeGuardsExplicit.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MakeGuardsExplicit.h`
Purpose: declares transform from guard intrinsic form to explicit widenable branch form. Key symbols: `MakeGuardsExplicitPass`, `run`. Dependencies: function PM. Integration: preserves guard widenability while moving representation into CFG form with deopt block and `llvm.experimental.widenable.condition`. Risks/study notes: distinct from `LowerGuardIntrinsic`; scheduling determines whether widenability is preserved or discarded.
