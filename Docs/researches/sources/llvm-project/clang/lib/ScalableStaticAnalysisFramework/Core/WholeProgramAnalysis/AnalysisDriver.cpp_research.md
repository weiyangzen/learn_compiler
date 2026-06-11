# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisDriver.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisDriver.cpp`
- Purpose: orchestrates analysis execution over an `LUSummary`, including dependency sorting, summary-analysis execution, derived-analysis execution, and WPASuite assembly.
- Important symbols/config: constructor taking `std::unique_ptr<LUSummary>`, `toposort`, `executeSummaryAnalysis`, `executeDerivedAnalysis`, `execute`, `run() &&`, `run(ArrayRef<AnalysisName>)`.
- Dependencies: `ErrorBuilder`, `AnalysisRegistry`, `DerivedAnalysis`, `SummaryAnalysis`, LLVM algorithms/errors.
- Integration role: runtime engine for whole-program analyses. It instantiates registered analyses, resolves dependencies via DFS topological sort, feeds summary data or prior results into each analysis, then stores outputs in `WPASuite`.
- Risks: dependency cycles surface as runtime errors; missing summary data for a summary analysis aborts execution; `executeDerivedAnalysis` treats unsorted dependencies as a fatal internal invariant breach; `run() &&` moves out `LU->IdTable` while the const overload copies it.
- Study notes: `toposort` stores instantiated analyses in postorder, so execution order is the dependency order. The `AnalysisBase::Kind` switch is the main dispatch seam between summary-backed and derived analyses.
