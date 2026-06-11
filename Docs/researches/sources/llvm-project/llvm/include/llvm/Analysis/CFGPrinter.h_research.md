# Research: sources/llvm-project/llvm/include/llvm/Analysis/CFGPrinter.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CFGPrinter.h`
- Purpose: external interface for CFG viewer/printer passes and DOT graph traits for function CFG visualization.
- Important symbols/config: passes `CFGViewerPass`, `CFGOnlyViewerPass`, `CFGPrinterPass`, `CFGOnlyPrinterPass`; `DOTFuncInfo` bundles `Function`, optional `BFI`/`BPI`, heat/edge-weight toggles, `ModuleSlotTracker`, and optional node-ID formatter.
- Dependencies/integration: depends on `BlockFrequencyInfo`, `BranchProbabilityInfo`, heat coloring utilities, IR CFG traits, DOT graph support. `DOTGraphTraits<DOTFuncInfo *>` formats node labels, branch labels, tooltips, heat coloring, and optional raw edge weights from profile metadata.
- Risks: visualization output changes with optional analyses present/absent; raw edge-weight display mixes normalized BPI percentages with scaled frequency-derived “W:” values, which can be misread as exact counts.
- Study notes: `CompleteNodeLabelString()` shows how LLVM prettifies block bodies for DOT output; `getEdgeAttributes()` is where CFG visualization becomes profile-aware.
