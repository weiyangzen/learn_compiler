# Research: sources/llvm-project/llvm/lib/Support/Statistic.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/Statistic.cpp`
- Runtime/statics infrastructure for LLVM `Statistic` counters, including registration, reset, and text/JSON printing.
- Important symbols are `TrackingStatistic::RegisterStatistic`, `StatisticInfo`, `EnableStatistics`, `PrintStatistics`, `PrintStatisticsJSON`, `GetStatistics`, and `ResetStatistics`; command-line knobs are `-stats` and `-stats-json`.
- Risks/study notes: behavior diverges sharply with `LLVM_ENABLE_STATS`; `reset()` explicitly allows concurrent updates to be lost after clearing, and lock-order comments show this code is sensitive to shutdown-time mutex interactions.
