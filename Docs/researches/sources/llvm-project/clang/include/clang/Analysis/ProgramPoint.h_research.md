# Research: sources/llvm-project/clang/include/clang/Analysis/ProgramPoint.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/ProgramPoint.h`
- Purpose: defines the symbolic-execution coordinate system for Clang analysis; a `ProgramPoint` is a compact tagged location in CFG/AST execution used as state identity and diagnostic anchor.
- Important symbols: `ProgramPoint::Kind` spans CFG edges, pre/post statement points, implicit calls, call enter/exit, loop exits, and `Epsilon`; storage is bit-packed across `Data2`, `L`, and `Tag` using `PointerIntPair`; typed wrappers (`PreStmt`, `PostStore`, `CallEnter`, `CallExitEnd`, etc.) provide safe accessors.
- Dependencies/integration: depends on `AnalysisDeclContext`, `CFG`, `LocationContext`, `Stmt`, `ReturnStmt`, and `ProgramPointTag`; used by the analyzer core and by `PathDiagnosticLocation::create(const ProgramPoint&)`. Risks/study notes: the representation assumes `Kind` fits in split 2-bit fields and that consumers respect the typed wrapper contracts; `DenseMapInfo` uses synthetic `BlockEntrance` keys, so null/sentinel handling is intentionally non-obvious.
