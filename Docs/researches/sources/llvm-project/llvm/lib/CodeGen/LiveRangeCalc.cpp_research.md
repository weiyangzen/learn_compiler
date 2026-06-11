# Research: sources/llvm-project/llvm/lib/CodeGen/LiveRangeCalc.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveRangeCalc.cpp`
- Purpose: lower-level engine that extends a `LiveRange` to uses, discovers reaching defs, inserts PHI-like value numbers, and updates SSA form for live intervals/ranges.
- Important symbols/configuration: `reset`, `extend`, `findReachingDefs`, `calculateValues`, `updateSSA`, `updateFromLiveIns`, `isDefOnEntry`, `isJointlyDominated`. `UndefVNI` is a sentinel representing undef reachability.
- Dependencies: requires `MachineFunction`, `SlotIndexes`, `MachineDominatorTree`, `MachineRegisterInfo`, and `LiveRangeUpdater`. Operates on `VNInfo` allocator and CFG predecessor structure.
- Integration role: algorithmic backend used by higher-level interval construction/editing code such as `LiveIntervals` and split/edit workflows. It converts sparse use/def facts into SSA-consistent live segments.
- Risks: heavy reliance on precise CFG + dominance + slot-index invariants. Sentinel `UndefVNI` and mixed defined/undef propagation make the multi-predecessor path subtle; debug builds explicitly fatal on invalid global physreg cases.
- Study notes: the key control split is “single unique reaching value” vs “multiple/undef-reaching values”. Read `findReachingDefs` first, then `updateSSA`, then `updateFromLiveIns`.
