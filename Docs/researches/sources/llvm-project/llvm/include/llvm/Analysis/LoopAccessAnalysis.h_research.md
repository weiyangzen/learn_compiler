# Research: sources/llvm-project/llvm/include/llvm/Analysis/LoopAccessAnalysis.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopAccessAnalysis.h`
- Purpose: comprehensive loop memory-dependence and runtime-check analysis, primarily supporting legality decisions for vectorization.
- Important symbols: `VectorizerParams`; `MemoryDepChecker` and nested `Dependence`; `RuntimeCheckingPtrGroup`, `RuntimePointerChecking`, `PointerDiffInfo`; `LoopAccessInfo`; helper APIs like `replaceSymbolicStrideSCEV`, `getPtrStride`, `getPointersDiff`, `sortPtrAccesses`, `isConsecutiveAccess`, `getStartAndEndForAccess`; manager/analysis classes.
- Dependencies: AA, ScalarEvolution, dominance, loop info, TTI/TLI, assumptions, diagnostics, variants/optionals.
- Integration role: central legality engine for loop vectorization, combining compile-time dependence proof with runtime memcheck generation and SCEV predicate collection.
- Risks: very analysis-heavy and assumption-heavy. Results are only valid if required runtime SCEV/memory checks are emitted. Partial runtime checking is explicitly possible; not all unknowns are recoverable. Convergent ops can block insertion of otherwise-generated checks.
- Study notes: separate the layers: dependence classification, pointer grouping/check generation, and the higher-level `LoopAccessInfo` summary. The comments around safe distances and dependence types are the conceptual core.
