# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CloneChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CloneChecker.cpp`
- Purpose: translation-unit-level clone detector that reports exact duplicate code and “suspicious” near-clones suggestive of copy-paste mistakes.
- Important symbols: checker options `MinComplexity`, `ReportNormalClones`, `IgnoredFilesPattern`; mutable `CloneDetector Detector`; bug types `BT_Exact` and `BT_Suspicious`; `reportClones()` versus `reportSuspiciousClones()`.
- Dependencies: `clang/Analysis/CloneDetection.h` provides `CloneDetector`, `StmtSequence`, `VariablePattern`, and clone constraints such as `RecursiveCloneTypeIIHashConstraint`, `OnlyLargestCloneConstraint`, `MatchingVariablePatternConstraint`.
- Integration role: `checkASTCodeBody()` feeds bodies into `Detector`; `checkEndOfTranslationUnit()` materializes clone groups once all bodies are seen, first for suspicious-clone analysis and optionally again for exact clone reporting.
- Risks: mutable checker state spans the whole translation unit, so correctness depends on the analyzer’s TU-level callback ordering. Suspicious-clone reporting only flags a single variable-pattern difference and intentionally ignores auto-suggestions due to accuracy concerns. File filtering is regex/pattern based, not semantic.
- Study notes: `makeLocation()` anchors reports to the start of `StmtSequence`; suspicious detection breaks after first qualifying pair per group, so it prefers signal over exhaustive reporting.
