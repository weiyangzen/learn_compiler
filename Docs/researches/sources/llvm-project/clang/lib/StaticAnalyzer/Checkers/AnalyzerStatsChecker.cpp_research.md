# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/AnalyzerStatsChecker.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/AnalyzerStatsChecker.cpp`
- Purpose: end-of-analysis checker that reports CFG reachability/exhaustion statistics for the root analyzed function or method.
- Important symbols/configuration: `STAT_COUNTER`s `NumBlocks` and `NumBlocksUnreachable`; `checkEndAnalysis()` scans the exploded graph for `BlockEntrance` points, computes unreachable CFG blocks, reports “Analyzer Statistics”, and emits extra “Sink Point” reports for exhausted blocks.
- Dependencies: exploded graph, bug reporter, `EntryPointStats`, source manager, CFG APIs.
- Integration role: internal statistics and regression/debug aid rather than a user-facing correctness checker.
- Risks: assumes entry and exit blocks are “reached” by convention and manually decrements unreachable count twice; output quality depends on graph completeness and exhausted-block bookkeeping.
- Study notes: emits reports through the normal bug-reporting pipeline, so stats appear as diagnostics associated with the analyzed declaration.
