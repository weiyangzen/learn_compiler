# Research: sources/llvm-project/llvm/lib/Analysis/CFGPrinter.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CFGPrinter.cpp`
- Purpose: emits/view DOT CFGs, optionally annotated with block frequency heat and branch probability weights.
- Important symbols/config:
  - CLI flags: `cfg-func-name`, `cfg-dot-filename-prefix`, `cfg-hide-unreachable-paths`, `cfg-hide-deoptimize-paths`, `cfg-hide-cold-paths`, `cfg-heat-colors`, `cfg-raw-weights`, `cfg-weights`.
  - `writeCFGToDotFile()` and `viewCFG()` construct `DOTFuncInfo` and dispatch to `WriteGraph`/`ViewGraph`.
  - `DOTFuncInfo`: carries `Function`, optional `BFI`/`BPI`, max frequency, and lazy `ModuleSlotTracker`.
  - Passes: `CFGViewerPass`, `CFGOnlyViewerPass`, `CFGPrinterPass`, `CFGOnlyPrinterPass`.
  - `DOTGraphTraits<DOTFuncInfo *>::computeDeoptOrUnreachablePaths` and `isNodeHidden`.
- Dependencies: `BlockFrequencyAnalysis`, `BranchProbabilityAnalysis`, DOT graph support, module slot tracking, post-order CFG traversal.
- Integration role: debugging/visualization front-end for CFG-related analyses; also hooks into `Function::viewCFG*` debugger helpers.
- Risks:
  - Hidden-path computation is structural and based only on visible termination/deopt conditions here.
  - Cold-path hiding divides by entry frequency; relies on BFI being available and meaningful.
  - Output filenames are directly derived from function names/prefixes.
- Study notes: the file is mostly orchestration; the actual node formatting is delegated to `DOTGraphTraits` and `CompleteNodeLabelString`.
