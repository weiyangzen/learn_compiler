# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/GCDAntipatternChecker.cpp

Source group: `group-004992-c806623f046e`
Grouped report: `Docs/researches/groups/group-004992-c806623f046e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/GCDAntipatternChecker.cpp`
- Purpose and role: AST-only performance checker for a GCD anti-pattern where async callbacks are turned into sync behavior via semaphores or dispatch groups.
- Important symbols and dependencies: matcher builders `findGCDAntiPatternWithSemaphore` and `findGCDAntiPatternWithGroup`; `WarnAtNode` binds the `dispatch_*_wait` call for diagnostics; `isTest` suppresses likely test code by name heuristics.
- Risks and study notes: purely syntactic and heuristic, so false positives/negatives are expected; only specific API spellings are matched; test suppression is broad (`test`/`mock` substring checks) and intentionally non-semantic.
