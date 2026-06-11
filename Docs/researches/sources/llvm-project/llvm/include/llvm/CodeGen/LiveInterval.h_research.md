# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveInterval.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveInterval.h`
- Purpose: foundational liveness representation for registers/stack slots, defining SSA-style live ranges, value numbers, subregister subranges, and bulk-update/query helpers used across register allocation and coalescing.
- Important symbols: `VNInfo`, `LiveQueryResult`, `LiveRange::Segment`, `LiveRange`, `LiveInterval` with nested `SubRange`, `LiveRangeUpdater`, and `ConnectedVNInfoEqClasses`.
- Dependencies: `SlotIndexes`, `LaneBitmask`, `MachineRegisterInfo`, `LiveIntervals`, coalescer support, and many LLVM ADTs.
- Integration role: this is one of the backend’s core data-model headers; nearly every serious MIR liveness, coalescing, splitting, and RA algorithm depends on these types and invariants.
- Risks/invariants: segments are half-open `[start,end)`, ordered, and tied to `VNInfo` defs; many APIs assume non-empty ranges, valid slot ordering, or non-active `segmentSet`. Subregister refinement and dead/PHI defs are subtle, especially around `read-undef` and lane masks.
- Study notes: break study into layers: `VNInfo` semantics, `LiveRange` segment management/querying, `LiveInterval` subrange modeling, then helpers for bulk edits and connected-component splitting. The inline comments around `Query`, `extendInBlock`, and subrange refinement are especially dense and important.
