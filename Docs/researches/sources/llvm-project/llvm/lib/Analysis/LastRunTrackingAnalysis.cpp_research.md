# Research: sources/llvm-project/llvm/lib/Analysis/LastRunTrackingAnalysis.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LastRunTrackingAnalysis.cpp`
- Purpose: Tracks which passes last ran so later passes can skip redundant work when IR has not materially changed.
- Important symbols/configuration: `LastRunTrackingInfo::shouldSkipImpl()` checks a `TrackedPasses` map keyed by `PassID`; `updateImpl()` either clears all tracked entries on change or updates compatibility callback for one pass. Hidden CLI flag `-disable-last-run-tracking` disables the whole mechanism. Statistics: `NumSkippedPasses`, `NumLRTQueries`.
- Dependencies: `Statistic`, `CommandLine`, analysis key machinery (`LastRunTrackingAnalysis::Key`).
- Integration role: Lightweight invalidation/skip heuristic layer for passes that opt into querying/updating this analysis.
- Risks: Any `Changed=true` event clears the entire tracking map, so granularity is coarse. Correctness depends on pass-supplied `CompatibilityCheckFn`; a bad predicate can cause incorrect skipping.
- Study notes: `shouldSkipImpl()` treats a null compatibility function as universally compatible and therefore skippable if the pass ID was seen before.
