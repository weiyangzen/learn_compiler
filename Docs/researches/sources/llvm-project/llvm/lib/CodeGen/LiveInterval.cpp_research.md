# Research: sources/llvm-project/llvm/lib/CodeGen/LiveInterval.cpp

Source group: `group-006285-0d865f9ccfcd`
Grouped report: `Docs/researches/groups/group-006285-0d865f9ccfcd_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveInterval.cpp`
Purpose: implements the core `LiveRange`/`LiveInterval` data structures and update algorithms used by register allocation, coalescing, and debug tracking.

Important symbols/configuration:
- `CalcLiveRangeUtilBase` plus vector/set specializations centralize live-range mutation logic for both `segments` storage modes.
- Core mutators include `createDeadDef`, `extendInBlock`, `addSegment`, `removeSegment`, `join`, `MergeSegmentsInAsValue`, and `MergeValueNumberInto`.
- `LiveRangeUpdater` is an incremental merge helper with explicit dirty-state invariants.
- `ConnectedVNInfoEqClasses` classifies connected value-number components and distributes them into split intervals.
- `LiveInterval::refineSubRanges`, `removeEmptySubRanges`, `computeSubRangeUndefs`, and `stripValuesNotDefiningMask` implement lane-mask/subregister handling.

Dependencies:
- Uses `SlotIndexes`, `MachineInstr`/`MachineOperand`, `MachineRegisterInfo`, `TargetRegisterInfo`, `LaneBitmask`, and coalescing helpers (`CoalescerPair`, `RegisterCoalescer`).
- Depends on `LiveRangeUtils.h` for updater support.

Integration role:
- This is the low-level interval algebra underneath `LiveIntervals`, `LiveIntervalCalc`, register coalescing, splitting, and any pass that queries or mutates live segments.
- `LiveDebugVariables` depends on these semantics when querying liveness and splitting variable locations.

Risks:
- Many methods assume strictly ordered, non-overlapping segments except where equal-value coalescing is allowed.
- The dual storage mode (`segments` vector vs `segmentSet`) means changes must preserve behavior across both implementations.
- `LiveRangeUpdater` correctness depends on nontrivial gap/spill invariants.
- Subrange refinement can intentionally leave invalid states for later verification if MIR is already bad.

Study notes:
- `overlaps` is intentionally copy-aware: some overlaps are tolerated when they occur at coalescable copy points.
- `VNInfo` lifetime is logical, not physical; dead values are marked unused and renumbered/compacted later.
- If this file feels sprawling, focus first on `createDeadDef`, `addSegment`, `join`, and `LiveRangeUpdater::add/flush`; those are the structural core.
