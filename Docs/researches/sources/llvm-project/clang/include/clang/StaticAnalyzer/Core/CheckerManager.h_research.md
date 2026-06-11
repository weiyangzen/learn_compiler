# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/CheckerManager.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/CheckerManager.h`
- Purpose: Central registry and dispatcher for analyzer checkers across AST and path-sensitive phases.
- Important symbols/configuration: `CheckerManager`, `CheckerFn`, `PointerEscapeKind`, `CheckerNameRef`, `ObjCMessageVisitKind`; registration APIs `getChecker`, `registerChecker`, `_registerFor*`; execution APIs `runCheckersForPreStmt`, `runCheckersForCallEvent`, `runCheckersForRegionChanges`, `runCheckersForPointerEscape`, `runCheckersForEvalCall`, etc.
- Dependencies: Requires AST/preprocessor context, `AnalyzerOptions`, `CheckerRegistryData`, diagnostics engine, exploded graph machinery, program state, regions, call events.
- Integration role: Owns singleton checker instances, tracks current checker name during registration, caches applicable statement/decl checkers, and fans out every analyzer callback to registered checkers.
- Risks: Callback dispatch volume is high, so cache design (`CachedStmtCheckersMap`, `CachedDeclCheckersMap`) is performance-critical. Event infrastructure requires both listeners and a dispatcher; missing dispatcher means events are never emitted. Ordering of registered checkers is implicit in vector insertion order and can affect state transformations.
- Study notes: The manager exposes both AST-time and path-sensitive hooks, so it is the main boundary between frontend-driven registration and engine-driven execution.
