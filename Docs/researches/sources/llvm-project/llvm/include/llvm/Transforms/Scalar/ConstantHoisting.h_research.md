# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ConstantHoisting.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ConstantHoisting.h`
Purpose: declares the full constant-hoisting implementation surface. Key symbols: internal namespace `consthoist` types (`ConstantUser`, `ConstantCandidate`, `RebasedConstantInfo`, `ConstantInfo`), `ConstantHoistingPass`, extensive helper methods and state (`TTI`, `DT`, `BFI`, `PSI`, candidate/info vectors, `ClonedCastMap`). Dependencies: target cost model, dominance, block frequency, profile summary, IR constant/GEP machinery. Integration: profitability-driven transform for expensive integer constants and simple constant-GEP expressions before codegen. Risks/study notes: this header exposes substantial algorithm structure; correctness/profitability hinge on candidate collection, rebasing, insertion-point selection, and cleanup of cloned casts.
