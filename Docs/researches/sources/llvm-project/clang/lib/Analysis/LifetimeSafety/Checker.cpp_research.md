# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Checker.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Checker.cpp`
- Purpose: final diagnostic pass for lifetime safety; consumes propagated loans, moved-loan state, and origin liveness to emit use-after-scope/return/invalidation warnings plus attribute suggestions and inferred annotations.
- Important symbols: `LifetimeChecker` owns maps for pending warnings and annotation diagnostics; `checkExpiry`, `checkInvalidation`, and `checkAnnotations` populate those maps; `issuePendingWarnings`, `suggestAnnotations`, `reportNoescapeViolations`, `reportLifetimeboundViolations`, `reportMisplacedLifetimebound`, and `inferAnnotations` turn analysis facts into frontend-facing actions.
- Dependencies/integration/risk/study notes: depends heavily on `FactManager`, `LoanPropagationAnalysis`, `MovedLoansAnalysis`, `LiveOriginsAnalysis`, annotation helpers, and `LifetimeSafetySemaHelper`; main risks are heuristic dominance handling (`Must/Maybe`), special cases around moved loans and cross-TU decl selection, and partial coverage for invalidated return escapes/TODO annotation kinds; this is the best file to read after understanding the fact vocabulary.
