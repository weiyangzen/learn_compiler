# Research: sources/llvm-project/llvm/lib/CodeGen/InterferenceCache.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InterferenceCache.cpp`
- Purpose: provides lazy, per-basic-block interference summaries for a physical register across live interval unions, fixed regunit ranges, and register-mask clobbers.
- Important symbols: `InterferenceCache::get()` manages a 32-entry round-robin cache keyed by physreg; `Entry::revalidate()` refreshes LIU tags; `Entry::update()` computes `BlockInterference {First, Last}` for a block and may precompute subsequent blocks.
- Dependencies: uses `LiveIntervalUnion`, `LiveIntervals`, `SlotIndexes`, `MachineFunction`, `TargetRegisterInfo`, regunit iteration, and `MachineOperand::clobbersPhysReg` for regmask handling.
- Integration role: supports register allocation/scheduling queries that need fast answers about whether a physreg interferes in a block without rescanning all underlying unions every time.
- Performance design: `PhysRegEntries` is a calloc’ed sparse-index buffer sized to `TRI->getNumRegs()` to avoid repeated `SmallVector` clear/resize overhead on large register files.
- Risks: entry validity is tag-based, so callers depend on LIU tag discipline; `update()` mutates cached iterators incrementally via `PrevPos`, making ordering assumptions important for performance and subtle for debugging.
- Study notes: note the modeling choice for regmask interference: first clobber uses the regmask slot, last clobber is modeled as a dead-def slot (`getDeadSlot()`), so cursors expose a conservative interference interval.
