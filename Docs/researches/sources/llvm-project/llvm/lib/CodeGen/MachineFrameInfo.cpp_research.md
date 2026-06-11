# Research: sources/llvm-project/llvm/lib/CodeGen/MachineFrameInfo.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineFrameInfo.cpp`
- Purpose: owns machine stack-frame object bookkeeping, alignment policy, pristine-register computation, stack-size estimation, call-frame sizing, and textual dumping.
- Important symbols/configuration: `ensureMaxAlignment`; `clampStackAlignment`; object creators `CreateStackObject`, `CreateSpillStackObject`, `CreateVariableSizedObject`, `CreateFixedObject`, `CreateFixedSpillStackObject`; `getPristineRegs`; `estimateStackSize`; `computeMaxCallFrameSize`.
- Dependencies: `MachineFunction`, `MachineRegisterInfo`, target frame lowering/register info/instr info, `BitVector`, debug printing.
- Integration role: central mutable frame model used through lowering, register allocation, PEI, and MIR printing.
- Risks: alignment behavior changes based on `StackRealignable`/`ForcedRealign`; `estimateStackSize` is explicitly coupled to PEI offset computation and can drift if one side changes; only default-stack objects are counted there.
- Study notes: fixed objects use negative indices and derive alignment from SP offset; the pristine-register calculation depends on callee-saved info already being finalized.
