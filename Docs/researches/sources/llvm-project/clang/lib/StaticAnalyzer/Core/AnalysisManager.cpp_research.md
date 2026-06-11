# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/AnalysisManager.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/AnalysisManager.cpp`
- Purpose: constructs and owns core analysis infrastructure, especially `AnalysisDeclContextManager` and diagnostic consumers.
- Important symbols: `AnalysisManager::AnalysisManager`, `anchor`, `FlushDiagnostics`, destructor.
- Dependencies: `ASTContext`, `Preprocessor`, `CheckerManager`, `AnalyzerOptions`, CFG build options, optional `CodeInjector`.
- Integration role: central setup point for CFG construction policy. Constructor wires many analyzer options into `AnaCtxMgr`, then force-enables “always add” CFG elements while tweaking a few selective flags.
- Risks: option interactions matter; constructor unconditionally calls `setAllAlwaysAdd()` and then overrides specific fields, so downstream behavior depends on this layering.
- Study notes: loop-exit CFG elements are enabled whenever loop unrolling is enabled; destructor simply flushes path diagnostics through all registered consumers.
