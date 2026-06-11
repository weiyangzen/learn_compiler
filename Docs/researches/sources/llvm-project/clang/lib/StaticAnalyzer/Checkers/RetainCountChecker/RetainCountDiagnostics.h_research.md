# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountDiagnostics.h

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountDiagnostics.h`
- Purpose: declares retain-count-specific bug types and the specialized bug report classes used by the checker.
- Important symbols: `RefCountBug` wraps `BugType` with a separate `ReportMessage`; `RefCountFrontend` owns concrete bug categories such as `UseAfterRelease`, `ReleaseNotOwned`, `LeakWithinFunction`, and `LeakAtReturn`.
- Integration role: `RefCountReport` and `RefLeakReport` specialize `PathSensitiveBugReport` so leaks can use allocation-site-based uniqueness and custom descriptions instead of the default bug message.
- Dependencies: relies on `PathDiagnostic`, `RetainSummaryManager` types, and bug reporter visitor infrastructure.
- Risks/study notes: leak reports intentionally override normal range handling and description generation; understanding `RefLeakReport` is necessary to explain why leak diagnostics often point at allocation sites rather than the function exit where the leak is discovered.
