# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineBlockFrequencyInfo.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineBlockFrequencyInfo.h`
- Purpose: machine CFG block-frequency analysis wrapper over `BlockFrequencyInfoImpl<MachineBasicBlock>`.
- Important API: construction/invalidation, `calculate`, `getBlockFreq`, relative-frequency helper, profile-count conversion, `isIrrLoopHeader`, incremental `onEdgeSplit`, `getEntryFreq`, printer/viewer, and legacy/new-PM pass wrappers.
- Dependencies/integration: depends on `MachineBranchProbabilityInfo` and `MachineLoopInfo`; consumers use it for layout, spill heuristics, and hot/cold decisions.
- Risks/study notes: frequencies are scaled integers, not absolute counts; callers should compare or normalize against entry frequency rather than assume semantic meaning of raw numbers.
