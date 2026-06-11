# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervals.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervals.h`
- Purpose: central machine-level liveness analysis for virtual registers, regmasks, and physreg regunits, built on `SlotIndexes`; it owns per-vreg `LiveInterval*`, on-demand regunit `LiveRange*`, and a `VNInfo::Allocator`.
- Important API: `getInterval`, `createEmptyInterval`, `shrinkToUses`, `extendToIndices`, `pruneValue`, `handleMove`, `repairIntervalsInRange`, `checkRegMaskInterference`, `splitSeparateComponents`; analysis/pass wrappers support both new and legacy PM.
- Dependencies/integration: tightly coupled to `MachineFunction`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `MachineDominatorTree`, `SlotIndexes`, and `LiveIntervalCalc`; foundational for regalloc and post-RA interval maintenance.
- Risks/study notes: correctness depends on index-map coherence when instructions/MBBs move; note separate tracking for regmask slots/bits for search/locality; physreg regunit caches can become inconsistent if selectively invalidated.
