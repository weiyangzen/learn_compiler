# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NullabilityChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NullabilityChecker.cpp`
- Purpose: path-sensitive nullability checker for `_Nonnull`/`_Nullable` violations on assignment, calls, returns, dereferences, ObjC messages, and explicit casts.
- Important state: `NullabilityMap` tracks `MemRegion* -> NullabilityState`; `PropertyAccessesMap` remembers recent ObjC property results; `InvariantViolated` suppresses follow-on diagnostics after a nullability contract is known broken.
- Key symbols: `getTrackRegion()`, `reportBugIfInvariantHolds()`, `checkInvariantViolation()`, `checkPreCall()`, `checkPreStmt(ReturnStmt)`, `checkPostObjCMessage()`, `evalAssume()`.
- Integration role: a single `CheckerFamily` implements many callbacks and backs multiple user-facing checker registrations via `REGISTER_CHECKER(...)`; `NeedTracking` is enabled only for checkers that require stateful propagation.
- Heuristics/risks: aggressively suppresses warnings after invariant breakage; trusts explicit casts; special-cases Cocoa APIs (`NSDictionary`, `NSArray`, `NSString` encoding methods), CG headers, ARC nil-initialized locals, and ObjC `init/copy` families. This reduces false positives but can hide real issues.
- Study notes: `Contradicted` is used as “most nullable” to suppress warnings after explicit contradiction; property access tracking is a targeted workaround for repeated nullable property loads inside nil-checked paths.
