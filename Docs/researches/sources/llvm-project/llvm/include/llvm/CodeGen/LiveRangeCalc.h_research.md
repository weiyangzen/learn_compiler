# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveRangeCalc.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveRangeCalc.h`
- Purpose: reusable engine for building/extending SSA live ranges, including PHI insertion and dominator-guided propagation; intended for repeated use across non-overlapping ranges.
- Important API: `reset`, `extend`, low-level `setLiveOutValue`, `addLiveInBlock`, `calculateValues`, and diagnostic `isJointlyDominated`; internal state tracks live-out maps, visited bits, per-range entry defined/undefined bitvectors, and pending live-ins.
- Dependencies/integration: driven by `MachineDominatorTree`, `SlotIndexes`, `MachineRegisterInfo`, `VNInfo::Allocator`; `LiveIntervals` delegates core range construction here.
- Risks/study notes: cache reuse is only safe for non-overlapping ranges; undefined-on-entry handling for `<def,read-undef>` subranges is explicit and easy to miss when reasoning about partial lanes.
