# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCAtSyncChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCAtSyncChecker.cpp`
- Purpose: path-sensitive checker for invalid `@synchronized(expr)` mutex expressions: undefined/uninitialized values and definite nil.
- Important symbols: `checkPreStmt(const ObjCAtSynchronizedStmt *)`, bug types `BT_null` and `BT_undef`.
- Integration role: pre-statement check on `ObjCAtSynchronizedStmt`; splits state with `assume()` and keeps only non-null continuation when value is under-constrained.
- Risks: only warns on definite nil or undefined; unknown values are ignored, so precision depends on prior symbolic reasoning.
- Study notes: nil mutex is modeled as non-fatal because execution continues, just without synchronization.
