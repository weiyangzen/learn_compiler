# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountChecker.h

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountChecker.h`
- Purpose: declares the core retain-count checker family for Core Foundation, Objective-C, and OSObject ownership tracking in the static analyzer.
- Important symbols: `RefVal` is the key typestate payload, carrying retain count, autorelease count, static `QualType`, ownership/error `Kind`, `ObjKind`, and limited ivar-access history via bitfields. `makeOwned()`/`makeNotOwned()` create canonical starting states; arithmetic/operators encode retain/release/autorelease transitions.
- Checker surface: `RetainCountChecker` subscribes to many analyzer callbacks (`Bind`, `DeadSymbols`, `BeginFunction`, `EndFunction`, `PostStmt`, `PostCall`, `RegionChanges`, `eval::Assume`, `eval::Call`), showing this checker both models effects and emits diagnostics.
- Dependencies: tightly coupled to `RetainSummaryManager`, path-sensitive state (`ProgramStateRef`, `SymbolRef`, `CallEvent`), and diagnostics types from `RetainCountDiagnostics.h`.
- Integration role: this header defines the public contract used by the retain-count implementation and diagnostics code, including error classification (`errorKindToBugKind`), leak processing, summary application, and special tags (`DeallocSentTag`, `CastFailTag`) consumed by visitors.
- Risks/study notes: `RefVal` bitfield widths are asserted but still fragile if enums expand; `getPreferredFrontend()` documents a known reporting ambiguity when both Cocoa and OSObject frontends are enabled; `IvarAccessHistory` is deliberately lossy, so direct-ivar ownership reasoning is approximate.
