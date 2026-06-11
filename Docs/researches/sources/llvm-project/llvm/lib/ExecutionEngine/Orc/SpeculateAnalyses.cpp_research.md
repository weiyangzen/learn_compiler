# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/SpeculateAnalyses.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/SpeculateAnalyses.cpp`
Purpose: static analysis queries for selecting callees to speculatively compile from IR. Important symbols are helper `findBBwithCalls`, base utilities `SpeculateQuery::findCalles` / `isStraightLine`, and query implementations `BlockFreqQuery` and `SequenceBBQuery`, which use BFI/BPI, hot-block heuristics, and CFG traversal around caller blocks. Dependencies include LLVM analyses (`BlockFrequencyAnalysis`, `BranchProbabilityAnalysis`, CFG/backedge helpers) and pass-manager setup. Risks/study notes: only direct callees are collected, heuristics are intentionally simple, there is a typo-heavy API surface (`Calles`) but behavior is clear, and `getCachedResult<BranchProbabilityAnalysis>` is assumed available after analysis registration.
