# Research: sources/llvm-project/llvm/lib/CodeGen/MachineRegisterInfo.cpp

Source group: `group-006293-7b64b423f171`
Grouped report: `Docs/researches/groups/group-006293-7b64b423f171_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineRegisterInfo.cpp`
Purpose: implements `MachineRegisterInfo`, the central MIR register database for virtual/physical register metadata, use-def chains, live-ins, CSR handling, and register-class/type constraints.

Important symbols/configuration:
- Constructor initializes subregister liveness based on CLI override `enable-subreg-liveness` or target default.
- Virtual register lifecycle: `createIncompleteVirtualRegister`, `createVirtualRegister`, `createGenericVirtualRegister`, `cloneVirtualRegister`, `clearVirtRegs`, `clearVirtRegTypes`.
- Constraint APIs: `setRegClass`, `setRegBank`, `constrainRegClass`, `constrainRegAttrs`, `recomputeRegClass`, `setType`.
- Use-def chain maintenance: `addRegOperandToUseList`, `removeRegOperandFromUseList`, `moveOperands`, `verifyUseList(s)`.
- Query/update helpers: `getVRegDef`, `getUniqueVRegDef`, non-debug single-use helpers, `replaceRegWith`, `clearKillFlags`, live-in queries and `EmitLiveInCopies`.
- Physical-register/CSR logic: `freezeReservedRegs`, `isConstantPhysReg`, `isPhysRegModified`, `isPhysRegUsed`, `disableCalleeSavedRegister`, `getCalleeSavedRegs`, `setCalleeSavedRegs`, `isReservedRegUnit`.

Dependencies:
- Relies on `TargetRegisterInfo`, `TargetInstrInfo`, `TargetSubtargetInfo`, `MachineInstr`, `MachineOperand`, and MIR invariants like SSA in some queries.
- Uses IR attributes for noreturn/unwind logic in `isNoReturnDef`.

Integration role:
- Core shared state used by almost every machine pass; many other files in this work item query `getVRegDef`, register classes, pressure sets, live-ins, and reserved regs.
- Mediates between generic MIR mutation and target-specific register constraints.

Risks:
- Use-def list integrity is critical; low-level methods manipulate intrusive operand chains directly.
- Some APIs assume SSA or unique defs (`getVRegDef`, `getUniqueVRegDef`); misuse outside those conditions can assert or misbehave.
- Physical register state has nuanced exceptions (`noreturn`/`nounwind`, reserved-by-user CSRs, alias checks), so callers need precise expectations.
- Mixed register-class/register-bank/type constraints can fail or silently narrow options.

Study notes:
- The file is best understood in layers: vreg creation/attrs, intrusive use-list maintenance, query helpers, then physreg/live-in/CSR management.
- `moveOperands` is especially important for understanding how operand storage relocation preserves register use-def chains.
