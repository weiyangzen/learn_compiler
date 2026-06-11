# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MBFIWrapper.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MBFIWrapper.h`
- Purpose: small wrapper over `MachineBlockFrequencyInfo` that also tracks frequencies for merged/newly created blocks.
- Important API: `getBlockFreq`, `setBlockFreq`, `getBlockProfileCount`, `view`, `getEntryFreq`, `getMBFI`; extra state lives in `MergedBBFreq`.
- Dependencies/integration: used by layout/tail-duplication style passes that mutate CFG without wanting to lose frequency information.
- Risks/study notes: wrapper can diverge from underlying `MBFI` if updates are partial; `std::optional<uint64_t>` profile counts preserve “unknown” state.
