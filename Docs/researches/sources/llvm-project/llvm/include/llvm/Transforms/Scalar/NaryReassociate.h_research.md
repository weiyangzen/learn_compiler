# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/NaryReassociate.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/NaryReassociate.h`
Purpose: declares n-ary reassociation aimed at reusing existing computations. Key symbols: `NaryReassociatePass`, old-PM glue `runImpl`, extensive helpers for binary ops, GEPs, min/max, and SCEV-based lookup map `SeenExprs`. Dependencies: `ScalarEvolution`, `DominatorTree`, `TargetLibraryInfo`, `TargetTransformInfo`, assumption cache. Integration: complements classic reassociation by using dominance and existing-expression reuse rather than rank-only canonicalization. Risks/study notes: correctness depends on SCEV equivalence and sign-extension details for GEPs; multiple iterations are explicitly part of the design.
