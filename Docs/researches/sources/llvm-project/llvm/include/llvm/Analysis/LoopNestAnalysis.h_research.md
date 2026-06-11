# Research: sources/llvm-project/llvm/include/llvm/Analysis/LoopNestAnalysis.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopNestAnalysis.h`
- Purpose: represents and analyzes loop nests, especially perfect nesting structure.
- Important symbols: `LoopNest`, `getLoopNest`, `arePerfectlyNested`, `getInterveningInstructions`, `getMaxPerfectDepth`, `skipEmptyBlockUntil`, `getPerfectLoops`, `getNestDepth`; `LoopNestAnalysis`; printer pass.
- Dependencies: loop analysis manager, `LoopInfo`, `ScalarEvolution`, STL helpers.
- Integration role: higher-level structural summary above individual `Loop` objects, useful for interchange/fusion/tiling-style reasoning.
- Risks: perfect-nest classification relies on structural/SCEV conditions and may reject valid-but-complex nests. `getInnermostLoop()` can return null when the nest has multiple deepest loops.
- Study notes: loops are stored in breadth-first order, which affects APIs like `getInnermostLoop` and depth queries.
