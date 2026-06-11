# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/PlaceSafepoints.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/PlaceSafepoints.h`
Purpose: declares GC safepoint placement pass. Key symbols: `PlaceSafepointsPass`, `run`, `runImpl(Function&, const TargetLibraryInfo&)`, `cleanup`. Dependencies: function PM and `TargetLibraryInfo`. Integration: inserts parseable call safepoints and polling safepoints ahead of `RewriteStatepointsForGC`. Risks/study notes: comments define important GC/runtime semantics; this pass establishes IR structure relied on by later GC lowering.
