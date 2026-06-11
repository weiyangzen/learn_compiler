# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DebugCheckers.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DebugCheckers.cpp`
- Purpose: collection of debug-only checkers that dump or visualize analyzer internals such as CFGs, dominators, liveness, call graphs, config, exploded graphs, and visited statements.
- Important symbols: one checker class per feature, e.g. `DominatorsTreeDumper`, `CFGViewer`, `CFGDumper`, `ConfigDumper`, `ExplodedGraphViewer`, `ReportStmts`.
- Dependencies: analyzer analyses (`Dominators`, `LiveVariables`, `CallGraph`), `ExprEngine`, `ExplodedGraph`, `Process::StandardErrHasColors`, and `AnalyzerOptions::ConfigTable`.
- Integration role: these are instrumentation frontends registered individually so users can opt into very targeted debug output without altering analyzer core.
- Risks: most dump to stderr or open graph viewers, so they are tooling/debug aids rather than stable diagnostics. `ReportStmts` intentionally emits a report on every visited statement and can flood output.
- Study notes: `LiveExpressionsDumper` uses `RelaxedLiveVariables`; `ConfigDumper` sorts config keys before printing; `CallGraphViewer/Dumper` operate at `TranslationUnitDecl` scope instead of per-body.
