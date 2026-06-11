# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopUtils.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopUtils.h`
Purpose: large utility surface for loop normalization, LICM-style motion, LCSSA formation, loop deletion/backedge breaking, reduction expansion, loop metadata handling, runtime alias checks, unswitch helpers, and general loop worklist utilities. Important symbols include `InsertPreheaderForLoop`, `formDedicatedExitBlocks`, `formLCSSA*`, `SinkAndHoistLICMFlags`, `sinkRegion`/`hoistRegion`, `deleteDeadLoop`, `promoteLoopAccessesToScalars`, reduction helpers like `createSimpleReduction`, loop-hint queries like `hasVectorizeTransformation`, trip-count/probability metadata helpers, and cloning/runtime-check helpers. Dependencies are broad: dominance, alias analysis, TTI/TLI, `MemorySSA`, `ScalarEvolution`, `OptimizationRemarkEmitter`, metadata, and loop-safety abstractions. Risk/study note: this header mixes CFG-changing utilities and pure IR/value helpers; call sites must track which analyses are preserved vs updated, especially around LCSSA, MemorySSA, and branch-weight metadata.
