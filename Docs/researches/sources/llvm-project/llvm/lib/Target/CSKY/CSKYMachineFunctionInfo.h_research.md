# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYMachineFunctionInfo.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYMachineFunctionInfo.h`
- Purpose: stores CSKY-specific per-`MachineFunction` state.
- Important symbols/configuration: tracks `GlobalBaseReg`, whether condition register spills occurred (`SpillsCR`), varargs frame index/save size, callee-save spill area size, LR spill status, and a monotonic `PICLabelUId`.
- Dependencies: derives from `MachineFunctionInfo`; clone support uses `DestMF.cloneInfo`.
- Integration role: this is the backend’s scratch state for frame lowering, PIC lowering, varargs handling, and CR/LR save decisions. It is instantiated by `CSKYTargetMachine::createMachineFunctionInfo`.
- Risks: almost all fields are plain mutable scalars with no invariants enforced. If a pass forgets to initialize one of them, later frame or PIC code may silently make wrong assumptions.
- Study notes: pair this with frame-lowering and call-lowering code elsewhere in the backend; this header tells you what state those passes are expected to communicate.
