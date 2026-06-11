# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoopVectorize.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoopVectorize.h`
- Purpose: public entry points for LLVM’s main loop vectorizer pass and its pass-level options/results.
- Important symbols: global flags `EnableLoopInterleaving`, `EnableLoopVectorization`; `LoopVectorizeOptions`; `LoopVectorizeResult`; `LoopVectorizePass`; `reportVectorizationFailure`; marker analysis `ShouldRunExtraVectorPasses`.
- Dependencies/config: function-level pass using many analyses held as member pointers (`SE`, `LI`, `TTI`, `DT`, `BFI`, `TLI`, `DB`, `AC`, `LAIs`, `ORE`, `PSI`, `AA`).
- Integration role: orchestrates legality, costing, and transformation for loops in a function; also bridges old PM via `runImpl`.
- Risks: member analyses are public and nullable, so internal setup order matters. The defaults in `LoopVectorizeOptions` are intentionally decoupled from command-line opt defaults, and the FIXME shows that historical compatibility is still affecting behavior.
- Study notes: the header documents the split between legacy LV and the VPlan-native path, which is useful context when reading related legality/cost-model code.
