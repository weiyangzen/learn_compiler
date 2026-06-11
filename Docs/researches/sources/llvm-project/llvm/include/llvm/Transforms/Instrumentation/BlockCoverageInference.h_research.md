# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/BlockCoverageInference.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/BlockCoverageInference.h`
- Purpose: computes a minimal set of CFG blocks that need direct coverage instrumentation to infer whole-function block coverage.
- Important symbols: `BlockCoverageInference`, `BlockSet`, dependency maps `PredecessorDependencies` and `SuccessorDependencies`, `shouldInstrumentBlock`, `getDependencies`, `getInstrumentedBlocksHash`, graph dump/view helpers.
- Dependencies/integration: function/CFG analysis utility, not itself a pass; meant to feed coverage instrumentation placement.
- Risks/study notes: inference is graph-structural, so correctness depends on reachability/dependency computation; `ForceInstrumentEntry` is the main visible policy override.
