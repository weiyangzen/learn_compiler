# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/EntryPointStats.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/EntryPointStats.cpp`
- Purpose: implements per-entry-point statistics collection and CSV export for analyzer runs.
- Important symbols:
  - process-global `Registry` holding stat definitions and `Snapshot`s.
  - stat classes: `CounterEPStat`, `UnsignedMaxEPStat`, `UnsignedEPStat`.
  - lifecycle: `EntryPointStat::lockRegistry`, `takeSnapshot`, `dumpStatsAsCSV`.
  - helpers: `checkStatName`, `consumeExplicitlySetStats`, `consumeMaxAndCounterStats`, `getUSR`.
  - `Registry::Snapshot::dumpAsCSV`: outputs `USR,File,DebugName,...`.
- Dependencies: `AnalysisDeclContext`, USR generation, LLVM managed statics, file system/raw streams.
- Integration role: instrumentation facility for recording analyzer metrics keyed by analyzed declaration.
- Risks:
  - registry is global and locked after setup; late registration asserts.
  - snapshot storage holds raw `Decl*`; cleanup depends on `ASTContext::AddDeallocation` hook to avoid stale pointers.
  - CSV field order depends on sorted stat registration and `enumerateStatVectors` ordering.
- Study notes: explicit-set stats differ from max/counter stats because “unset” is meaningful and serialized as empty CSV cells.
