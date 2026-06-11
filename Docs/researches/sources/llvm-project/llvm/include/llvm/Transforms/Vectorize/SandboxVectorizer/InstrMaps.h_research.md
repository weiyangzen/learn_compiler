# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/InstrMaps.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/InstrMaps.h`
- Purpose: tracks mapping between original scalar SandboxIR values and vectorization `Action`s.
- Important symbols: `Action`, `InstrMaps`, `OrigToVectorMap`, `VectorToOrigLaneMap`, `registerVector`, `getVectorForOrig`, `getOrigLane`.
- Dependencies/config: depends on `LegalityResult`, SandboxIR `Value`, and `VecUtils::getNumLanes`.
- Integration role: enables reuse/unpacking decisions during recursive vectorization, especially diamond-reuse cases where existing vectorized values can satisfy later bundles.
- Risks: `registerVector` asserts one original maps to only one vector action; that is a simplifying invariant that may constrain future transformations. `Action` stores raw pointers to operand actions and legality results, so lifetime ownership must stay external.
- Study notes: `UserBndl` and `Depth` in `Action` suggest the vectorizer records both producer bundle and the user context that demanded it.
