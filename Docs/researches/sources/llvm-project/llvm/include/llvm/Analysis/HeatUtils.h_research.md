# Research: sources/llvm-project/llvm/include/llvm/Analysis/HeatUtils.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/HeatUtils.h`
- Purpose: utility declarations for profile-heat reporting.
- Important symbols: `getNumOfCalls`, `getMaxFreq`, `getHeatColor(uint64_t, uint64_t)`, `getHeatColor(double)`.
- Dependencies: `BlockFrequencyInfo`, `Function`, `std::string`.
- Integration role: presentation helper for tools/passes that colorize hotness based on call counts or block frequency.
- Risks/study notes: this is a pure declaration header; semantics beyond comments are not visible. Call-count and heat mapping policies live elsewhere.
