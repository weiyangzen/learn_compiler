# Research: sources/llvm-project/llvm/lib/Analysis/LoopNestAnalysis.cpp

Source group: `group-006256-4d32e8966c86`
Grouped report: `Docs/researches/groups/group-006256-4d32e8966c86_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LoopNestAnalysis.cpp`
- Purpose: analyzes loop nests, especially whether adjacent loops form a perfect nest and what code structurally intervenes between them.
- Important symbols: `LoopNest`, `arePerfectlyNested`, `analyzeLoopNestForPerfectNest`, `getInterveningInstructions`, `getPerfectLoops`, `getMaxPerfectDepth`, and utility `skipEmptyBlockUntil`.
- Dependencies: uses breadth-first/depth-first traversal, `Loop` structural queries, `ScalarEvolution` loop bounds, `ValueTracking::isSafeToSpeculativelyExecute`, and guard/latch compare inspection.
- Integration role: packages an outermost loop plus descendants into a nest summary and provides a printer pass. It is a structural analysis other loop optimizations can query when they require perfect nesting.
- Risks: deliberately strict. It requires simplify/rotated form, single-child nesting, specific guard/latch flow, and only “safe” instructions around the inner loop. If bounds are unknown or extra code appears in headers/latches/preheaders/exit, it degrades to imperfect or invalid.
- Study notes: understand `checkLoopsStructure` first; it defines the CFG shape contract. Then read `checkSafeInstruction`, which defines the allowed non-loop-body instructions that still preserve “perfect nest” status.
