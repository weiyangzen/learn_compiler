# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervalCalc.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervalCalc.h`
- Purpose: declares `LiveIntervalCalc`, a specialization of `LiveRangeCalc` for constructing and extending `LiveInterval` liveness for registers and stack slots.
- Important symbols: private `extendToUses` overload handling lane masks and optional parent `LiveInterval`, public `createDeadDefs`, `calculate`, and `constructMainRangeFromSubranges`.
- Dependencies: `LiveRangeCalc`, `LiveInterval`, `MachineDomTreeNode`, and subregister lane-mask concepts.
- Integration role: procedural builder/mutator for the `LiveInterval` data model, likely used by `LiveIntervals` analysis and related repair/recompute code.
- Risks/invariants: comments make SSA dominance requirements explicit; subrange extension must account for `read-undef` defs and lane-specific liveness, which is easy to get wrong. `constructMainRangeFromSubranges` expects an empty main range beforehand.
- Study notes: this header is a thin algorithm declaration layer atop `LiveInterval`; understanding it depends on the liveness semantics defined there.
