# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveStacks.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveStacks.h`
- Purpose: live-interval analysis for stack slots rather than registers, storing a `LiveInterval` per stack slot and its register class.
- Important API: `getOrCreateInterval`, `getInterval`, `hasInterval`, `getIntervalRegClass`, `init`, `releaseMemory`, `print`; wrappers exist for legacy and new PM.
- Dependencies/integration: keyed by stack-slot index, tied to `TargetRegisterInfo` and `TargetRegisterClass`; analogous to `LiveIntervals` but for spill slots.
- Risks/study notes: public API assumes non-negative slot indices via asserts; interval storage is by value in an `unordered_map`, so iterator/reference stability should be considered when mutating the map.
