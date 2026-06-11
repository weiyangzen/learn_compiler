# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocBasic.cpp

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocBasic.cpp`
- Purpose: minimal spill-weight-priority allocator built on `RegAllocBase`; spills aggressively and serves as a baseline/simple allocator.
- Important symbols:
  - Pass registration: `basicRegAlloc`, `RABasic::ID`, `INITIALIZE_PASS_*`.
  - `spillInterferences`, `selectOrSplit`, `runOnMachineFunction`.
  - `LiveRangeEdit::Delegate` hooks: `LRE_CanEraseVirtReg`, `LRE_WillShrinkVirtReg`.
- Configuration/behavior:
  - Depends on many standard codegen analyses: `LiveIntervals`, `LiveRegMatrix`, `VirtRegMap`, `MachineLoopInfo`, `MBFI`, dominators, live stacks, PSI, etc.
  - `selectOrSplit` tries free regs first, then spillable virtual-register interferences with lower/equal weight, otherwise spills the current interval.
  - Interferences are gathered per reg unit via `Matrix->query`; duplicates are skipped when actually spilling.
- Dependencies:
  - `AllocationOrder`, `VirtRegAuxInfo` for spill weights/hints, inline spiller creation, `LiveRangeEdit`, `LiveIntervalUnion`.
- Integration role:
  - Concrete legacy register allocator selectable via registry name `"basic"`.
  - Exercises the generic allocator framework without the greedy allocator’s advanced heuristics.
- Risks:
  - Extremely simple policy can cause poor code quality and many spills.
  - `spillInterferences` bails if any interference is heavier or unspillable, so behavior is sensitive to spill weights.
  - No sophisticated recoloring or region splitting; compile-time is predictable but allocation quality is weak.
- Study notes:
  - Good reference implementation for how `RegAllocBase` is meant to be subclassed.
  - `runOnMachineFunction` is short and shows the standard setup order: init analyses, compute weights, create spiller, allocate, post-optimize.
