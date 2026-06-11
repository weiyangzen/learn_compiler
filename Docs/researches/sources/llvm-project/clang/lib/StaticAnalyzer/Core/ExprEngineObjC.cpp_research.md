# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExprEngineObjC.cpp

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExprEngineObjC.cpp`
- Purpose: adds `ExprEngine` transfer functions for Objective-C ivar access, `@synchronized`, fast enumeration, and message sends.
- Important symbols/config:
  - `VisitLvalObjCIvarRefExpr` computes ivar lvalues using `state->getLValue(Ex->getDecl(), baseVal)`.
  - `VisitObjCForCollectionStmt` and helper `populateObjCForDestinationSet()` model fast-enumeration by splitting into “has elements” vs “empty” states and binding a conjured element value.
  - `VisitObjCMessage` implements nil-receiver handling, ObjC-specific checker callbacks, and fallback to `defaultEvalCall`.
- Dependencies:
  - Objective-C AST nodes (`ObjCIvarRefExpr`, `ObjCForCollectionStmt`, `ObjCMessageExpr`), `CallEventManager`/`ObjCMethodCall`, checker hooks, and symbolic value creation via `SymbolManager`.
- Integration role:
  - Extends generic call machinery with ObjC-specific semantics, especially receiver-nil behavior and ObjC callback families (`runCheckersForPreObjCMessage`, `runCheckersForObjCMessageNil`, `runCheckersForPostObjCMessage`).
  - Keeps argument-construction cleanup aligned with normal call handling by reusing `finishArgumentConstruction()`.
- Risks:
  - Nil-message handling intentionally drops ambiguous nil paths once a non-nil assumption is chosen, trading coverage for fewer false positives.
  - Fast enumeration is highly approximate: it does not model `NSFastEnumeration` state, only symbolic element presence/absence.
  - `@synchronized` is effectively checker-only here; no intrinsic locking semantics are modeled in this file.
- Study notes:
  - The key design choice is the constrained non-nil assumption for ambiguous receivers, explained inline with the implication constraint the analyzer cannot yet represent.
  - Compare `VisitObjCMessage` with generic `evalCall()` flow in the previous file to see where ObjC semantics fork and where they rejoin.
