# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoopVectorizationLegality.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoopVectorizationLegality.h`
- Purpose: declares the legality-analysis layer for loop vectorization, plus loop hint handling and late requirements tracking.
- Important symbols: `LoopVectorizeHints`, `LoopVectorizationRequirements`, `HistogramInfo`, `UncountableExitTrait`, `LoopVectorizationLegality` and its query APIs (`canVectorize`, `canVectorizeFPMath`, `isConsecutivePtr`, `isUniform`, `isMaskRequired`, reduction/induction accessors).
- Dependencies/config: large dependency surface across loop analysis, loop access analysis, scalar evolution, alias analysis, demanded bits, profile/BFI/TTI/TLI, and loop metadata helpers from `LoopUtils.h`.
- Integration role: gatekeeper for the main loop vectorizer; it computes legality facts consumed later by the cost model and vector IR generation.
- Risks: class maintains substantial mutable state (`Reductions`, `Inductions`, masked-op sets, histogram list, exiting-block classification). Reuse across loops without reset would be unsafe; correct behavior depends on many side analyses being in sync. Early-exit support is explicitly constrained and easy to get wrong if extended.
- Study notes: comments are especially valuable here; they document exact unsupported/partially supported cases such as uncountable early exits, FP reordering, and tail folding by masking.
