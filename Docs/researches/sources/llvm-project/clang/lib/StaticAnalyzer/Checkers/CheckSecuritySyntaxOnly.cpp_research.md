# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckSecuritySyntaxOnly.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckSecuritySyntaxOnly.cpp`
- Purpose: flow-insensitive AST walker that emits security diagnostics for dangerous C/POSIX/ObjC APIs, float loop counters, and unchecked privilege-dropping calls.
- Important symbols: `ChecksFilter` is the feature/registration switchboard; `ReportPolicy` controls Annex K reporting; `WalkAST` dispatches by callee/selector name via `StringSwitch`; `SecuritySyntaxChecker` caches `shouldReportAnnexKRelated()` once per translation unit.
- Dependencies: uses `StmtVisitor`, `BugReporter`, `AnalysisDeclContext`, `AnnexKDetection`, `TargetInfo`, and analyzer registration APIs. `isArc4RandomAvailable()` gates RNG warnings by target triple.
- Integration role: one backend checker serves many frontend checker names through `REGISTER_CHECKER(...)`; `registerDeprecatedOrUnsafeBufferHandling()` also parses checker option `ReportMode` with accepted values `all`, `actionable`, `c11-only`.
- Risks: mostly name/signature-based matching, so wrappers/indirect calls are invisible; several checks only fire on exact prototypes or string literals; `checkUncheckedReturnValue()` only sees discarded top-level `CallExpr`s in `CompoundStmt`; target/platform gating can suppress warnings; Annex K warnings depend on language mode / availability, not call-site intent.
- Study notes: `checkCall_mktemp()` intentionally falls back to `checkCall_mkstemp()` when the stronger checker is off; `strcpy` has one bounded-array/string-literal suppression; ObjC `decodeValueOfObjCType:at:` warning is platform-version gated; diagnostic texts are assembled inline, so behavior is easy to trace from each `checkCall_*`.
