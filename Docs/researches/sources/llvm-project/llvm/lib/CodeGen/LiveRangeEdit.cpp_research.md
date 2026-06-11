# Research: sources/llvm-project/llvm/lib/CodeGen/LiveRangeEdit.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveRangeEdit.cpp`
- Purpose: edit helper for splitting/spilling/rematerializing virtual live ranges and cleaning up dead code after edits.
- Important symbols/configuration: `createEmptyIntervalFrom`, `createFrom`, `canRematerializeAt`, `rematerializeAt`, `foldAsLoad`, `eliminateDeadDef`, `eliminateDeadDefs`, `calculateRegClassAndHint`. Statistics track DCE, folded loads, fractured ranges, rematerializations.
- Dependencies: depends on `LiveIntervals`, `VirtRegMap`, `MachineRegisterInfo`, `TargetInstrInfo`, and spill-weight/regclass recomputation helpers.
- Integration role: this is the imperative “surgery” layer used by register allocators and splitters after deciding to spill/split/rematerialize. It coordinates interval edits with instruction deletion/folding and VRM ancestry bookkeeping.
- Risks: mixes semantic transforms with liveness maintenance. The rematerialization preservation path intentionally keeps some dead defs alive via `DeadRemats`, and physreg-reading dead defs are degraded to `KILL` instead of erased, which is easy to misread.
- Study notes: `eliminateDeadDef` is the densest function; it encodes many edge cases for original regs, remat preservation, physreg reads, and subranges. `foldAsLoad` is a good example of instruction replacement plus interval repair.
