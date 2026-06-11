# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveRegMatrix.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveRegMatrix.h`
- Purpose: interference matrix for assigned virtual registers versus physical register units, used by register allocators to validate assignments.
- Important API: `checkInterference` variants, `assign`, `unassign`, `isPhysRegUsed`, `checkRegMaskInterference`, `checkRegUnitInterference`, `query`, `getLiveUnions`; `InterferenceKind` orders severity from free to regmask.
- Dependencies/integration: backed by one `LiveIntervalUnion` per regunit plus cached queries; depends on `LiveIntervals`, `VirtRegMap`, and `TargetRegisterInfo`.
- Risks/study notes: callers must `invalidateVirtRegs()` after live-range edits or cached answers go stale; `unassign(..., ClearAllReferencingSegments=true)` exists specifically for empty/changed intervals.
