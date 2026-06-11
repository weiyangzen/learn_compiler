# Research: sources/llvm-project/llvm/include/llvm/Analysis/BlockFrequencyInfo.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/BlockFrequencyInfo.h`
Purpose: analysis wrapper for estimated basic-block execution frequencies. Important symbols are `BlockFrequencyInfo`, `getBlockFreq`, `getBlockProfileCount`, `getProfileCountFromFreq`, `isIrrLoopHeader`, `setBlockFreq`, `setBlockFreqAndScale`, `calculate`, `printBlockFreq`, and the new/legacy pass wrappers. Dependencies are `BranchProbabilityInfo`, `LoopInfo`, `BlockFrequency`, and pass infrastructure; the actual algorithm sits behind `BlockFrequencyInfoImpl<BasicBlock>`. Risks/study notes: the header warns loops should be simplified before analysis, raw frequencies are relative to `ENTRY_FREQ` rather than standalone counts, and synthetic profile counts are optional so callers must handle `std::optional` absence.
