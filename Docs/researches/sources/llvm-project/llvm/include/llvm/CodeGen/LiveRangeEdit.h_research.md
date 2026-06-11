# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveRangeEdit.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveRangeEdit.h`
- Purpose: mutation helper for splitting/spilling a parent virtual register into new vregs without mutating the parent interval itself.
- Important API: creation (`createFrom`, `create`, `createEmptyInterval`), rematerialization (`canRematerializeAt`, `rematerializeAt`, `markRematerialized`), cleanup (`eraseVirtReg`, `eliminateDeadDefs`), and post-split class/hint recomputation.
- Dependencies/integration: sits between `MachineRegisterInfo`, `LiveIntervals`, `VirtRegMap`, `TargetInstrInfo`, and allocator clients; uses MRI delegate callbacks to capture newly created vregs.
- Risks/study notes: dead-remat handling uses dummy registers and `pop_back`; delegate hooks are the extension point for owners; correctness hinges on matching subranges and kill semantics (`useIsKill`).
