# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/HotColdSplitting.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/HotColdSplitting.h`
- Purpose: outlines cold regions into separate functions to improve locality/size.
- Important symbols: helper class `HotColdSplitting` with methods like `isFunctionCold`, `isBasicBlockCold`, `outlineColdRegions`, `extractColdRegion`; public pass `HotColdSplittingPass`.
- Dependencies/integration: consumes `ProfileSummaryInfo`, `BlockFrequencyInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`, `AssumptionCache`, `CodeExtractor`, `CodeExtractorAnalysisCache`.
- Risks/study notes: highly profile-sensitive; uses injected analysis getters rather than owning analysis objects, so pass setup matters. Benefit checks are target-aware, which means behavior can differ by backend.
