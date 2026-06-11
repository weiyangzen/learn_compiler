# Research: sources/llvm-project/llvm/include/llvm/MC/StringTableBuilder.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/StringTableBuilder.h`
Utility for building format-specific string tables with optional suffix deduplication/reordering, per-string priorities, alignment, finalization modes, and output writing. Important behavior: offsets returned by `add()` are unstable after `finalize()` but preserved by `finalizeInOrder()`, so users must pick the mode that matches their offset bookkeeping.
