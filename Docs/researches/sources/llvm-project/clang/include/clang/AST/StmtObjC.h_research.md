# Research: sources/llvm-project/clang/include/clang/AST/StmtObjC.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/StmtObjC.h`
- Purpose: Objective-C-specific statement AST nodes for collection loops, exception handling, synchronization, throws, and autorelease pools.
- Important symbols:
  - `ObjCForCollectionStmt`
  - `ObjCAtCatchStmt`, `ObjCAtFinallyStmt`, `ObjCAtTryStmt`
  - `ObjCAtSynchronizedStmt`
  - `ObjCAtThrowStmt`
  - `ObjCAutoreleasePoolStmt`
- Storage patterns:
  - Most nodes use fixed `Stmt *` fields/arrays.
  - `ObjCAtTryStmt` uses trailing storage for try body, catch blocks, and optional finally block in source order.
- Dependencies: `Stmt.h` and LLVM compiler support macros.
- Integration role: provides the Objective-C statement surface needed by parsing/sema and by generic AST visitors via normal `children()` traversal.
- Risks:
  - `ObjCAtCatchStmt::hasEllipsis()` is encoded by `ExceptionDecl == nullptr`, so null does double duty as syntax information.
  - `ObjCAtTryStmt` packs optional finally and variable catch count into bitfields/trailing storage; slot math must stay aligned with `numTrailingStatements()`.
- Study notes: `ObjCAtTryStmt` is the main structural node here; the other ObjC statement nodes are comparatively thin wrappers around a few children and locations.
