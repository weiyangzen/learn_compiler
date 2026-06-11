# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/EntryPointStats.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/EntryPointStats.h`
Purpose: per-entry-point statistic collection layered on top of LLVM tracking statistics. Important symbols are `EntryPointStat` registry/snapshot/dump APIs, concrete stat types (`CounterEPStat`, `UnsignedMaxEPStat`, `UnsignedEPStat`), translation-unit wrappers, and macros `STAT_COUNTER`/`STAT_MAX`. Integration role is analysis instrumentation/reporting rather than core semantics; risks are registry/global-state coupling and one-shot semantics like `UnsignedEPStat::set()` asserting if set twice.
