# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ModuloSchedule.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ModuloSchedule.h`
- Purpose: represents modulo/software-pipelined loop schedules and several expansion strategies that rewrite MIR loops to realize them.
- Important symbols: `ModuloSchedule` stores instruction order plus per-instruction `Cycle`/`Stage`; `ModuloScheduleExpander`, `PeelingModuloScheduleExpander`, and `ModuloScheduleExpanderMVE` are three rewrite strategies; `ModuloScheduleTestAnnotater` emits MIR-visible annotations for tests.
- Dependencies: `MachineLoop`, `MachineFunction`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetSubtargetInfo`, `LiveIntervals`, loop utilities.
- Integration role: downstream half of software pipelining: a scheduler computes stages/cycles, these expanders materialize prologs/kernel/epilogs and repair phis/lifetimes/branches.
- Risks: loop-carried value handling is intricate; multiple expansion strategies imply nontrivial invariants; lots of mutable state maps (`VRMap`, `InstrMap`, stage diff tables) make miscompilation risk high if assumptions break.
- Study notes: first understand `ModuloSchedule`’s schedule model, then compare the three expansion approaches: in-place expansion, kernel peeling, and MVE-based unrolling.
