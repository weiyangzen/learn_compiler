# Research: sources/llvm-project/llvm/include/llvm/MCA/Instruction.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Instruction.h`
Purpose: core simulation data model for operands, reads/writes, resource usage, instruction descriptors, dynamic instruction state, and instruction references. Important symbols: `MCAOperand`, `WriteDescriptor`, `ReadDescriptor`, `CriticalDependency`, `WriteState`, `ReadState`, `CycleSegment`, `ResourceUsage`, `InstrDesc`, `InstructionBase`, `Instruction`, and `InstRef`. Dependencies: ADT containers, `MCRegister.h`, math helpers, debug output. Integration role: every major MCA component exchanges `InstRef`/`Instruction`, uses `InstrDesc` to know resource/register effects, and updates `WriteState`/`ReadState` to propagate dependencies and execution timing. Risks/study notes: many semantics hinge on staged transitions (`IS_DISPATCHED` through `IS_RETIRED`) and `UNKNOWN_CYCLES`; partial-register and eliminated-write handling is subtle and central to accuracy.
