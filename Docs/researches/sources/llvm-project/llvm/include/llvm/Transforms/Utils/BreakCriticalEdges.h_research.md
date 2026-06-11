# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/BreakCriticalEdges.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/BreakCriticalEdges.h`
- Purpose: declares a pass that breaks all critical CFG edges by inserting intermediary blocks.
- Important symbols: `BreakCriticalEdgesPass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: thin wrapper pass over CFG splitting utilities; optional pass in the new PM.
- Risks/study notes: header notes CFG invalidation but possible dominator-tree updates; useful mainly for passes that cannot handle critical edges directly.
