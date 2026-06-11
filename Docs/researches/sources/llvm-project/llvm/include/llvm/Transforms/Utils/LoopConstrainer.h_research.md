# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopConstrainer.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopConstrainer.h`
- Purpose: machinery for constraining a loop’s iteration space to a subrange by carving out pre/main/post loops.
- Important symbols/config: `LoopStructure` captures a restricted canonical loop form (single latch/exiting block plus canonical IV components); `LoopConstrainer::SubRanges`; internal clone/range-rewrite/preheader/PHI-rewrite helpers; `run()` entry point.
- Dependencies/integration: depends on `Loop`, `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `ValueMapper`, `CondBrInst`, `PHINode`; expects loop pass manager callback to register new loops.
- Risks/study notes: only a narrow class of loops is supported, formalized by `LoopStructure::parseLoopStructure`; comments highlight temporary invalid IR during cloning/rewrite phases, so analysis preservation is delicate.
