# Research: sources/llvm-project/llvm/lib/CodeGen/MBFIWrapper.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MBFIWrapper.cpp`
- Purpose: thin wrapper around `MachineBlockFrequencyInfo` that can override frequencies/profile counts for merged or newly created blocks.
- Important symbols/configuration: `getBlockFreq`, `setBlockFreq`, `getBlockProfileCount`, `getEntryFreq`, `view`, internal `MergedBBFreq` map.
- Dependencies: `MachineBlockFrequencyInfo`, `BlockFrequency`, `std::optional`.
- Integration role: preserves a consistent interface while allowing transforms like tail duplication / block placement to consult adjusted frequencies without mutating the underlying MBFI.
- Risks: profile counts are recomputed from modified frequency only when the block exists in `MergedBBFreq`; clients need to remember overrides are partial.
- Study notes: very small file; the main design point is override-on-read rather than eager synchronization back into MBFI.
