# Research: sources/llvm-project/llvm/lib/CodeGen/LocalStackSlotAllocation.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LocalStackSlotAllocation.cpp`
- Purpose: pre-assign local frame indices into a contiguous local stack area and optionally create virtual base registers for frame references that may go out of immediate range.
- Important symbols/configuration: `LocalStackSlotImpl::runOnMachineFunction`, `calculateFrameObjectOffsets`, `AdjustStackOffset`, `AssignProtectedObjSet`, `insertFrameReferenceRegisters`, `lookupCandidateBaseReg`. Statistics: allocations, base registers, replacements.
- Dependencies: `MachineFrameInfo`, `TargetFrameLowering`, `TargetRegisterInfo`, frame-index operand inspection, target hooks `requiresVirtualBaseRegisters`, `needsFrameBaseReg`, `getFrameIndexInstrOffset`, `materializeFrameBaseRegister`, `resolveFrameIndex`.
- Integration role: frame-layout prepass that shapes local object offsets before PEI and reduces later out-of-range addressing problems by seeding reusable virtual base registers.
- Risks: offset math is target-direction-sensitive (`StackGrowsDown`), stack protector placement is special-cased, and base-register reuse is purely local/linear over sorted references. Only first FI operand per instruction is considered for collection.
- Study notes: understand it as two phases: lay out objects into `LocalOffsets`, then rewrite FI references opportunistically. The pass intentionally leaves stack-protector FIs untouched for PEI.
