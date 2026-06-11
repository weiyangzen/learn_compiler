# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CMakeLists.txt

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CMakeLists.txt`
- Purpose: defines the `clangStaticAnalyzerCore` library build for the Static Analyzer core.
- Important configuration:
  - `LLVM_LINK_COMPONENTS`: `FrontendOpenMP`, `Support`.
  - `add_clang_library(clangStaticAnalyzerCore ...)`: enumerates all core analyzer implementation units, including `BugSuppression.cpp`, `CallEvent.cpp`, `CoreEngine.cpp`, state/store/constraint machinery, diagnostics backends, and solver integrations.
  - `LINK_LIBS`: major Clang dependencies such as `clangAST`, `clangAnalysis`, `clangFrontend`, `clangLex`, `clangToolingCore`, `clangUnifiedSymbolResolution`.
  - `DEPENDS omp_gen`: generated OpenMP artifacts must exist before this target.
- Integration role: this is the composition point for the core analyzer library; file membership here shows what is considered part of core path-sensitive infrastructure.
- Risks:
  - source list is manual, so omissions/additions can silently break linkage or feature registration.
  - broad link surface means API churn in AST/analysis/frontend libraries propagates here quickly.
- Study notes: useful as a subsystem map; this directory is the central engine layer, not individual checker implementations.
