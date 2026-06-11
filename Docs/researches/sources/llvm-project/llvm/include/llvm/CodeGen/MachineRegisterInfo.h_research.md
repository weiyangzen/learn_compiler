# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineRegisterInfo.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineRegisterInfo.h`
- Purpose: central registry for virtual/physical register metadata, use-def chains, live-ins, register classes/banks/types, and reserved/used physreg state.
- Important symbols: delegate hooks notify new/cloned vregs; `VRegInfo` maps vregs to `(RegClassOrRegBank, use-def head)`; many iterator families walk reg operands/instructions/bundles with or without debug uses; APIs manage SSA/liveness state, CSR updates, reserved regs, reg classes/banks/types, allocation hints, live-ins, and utility queries like `getVRegDef`, `replaceRegWith`, `hasOneNonDBGUse`; nested `defusechain_iterator` implementations rely on `MachineOperand` intrusive links.
- Dependencies: `MachineBasicBlock`, `MachineFunction`, `MachineInstr`, `MachineInstrBundle`, `MachineOperand`, register banks/classes/subtarget info, `LLT`, lane masks, many ADT containers.
- Integration role: arguably the core mutable analysis/state object for MIR register semantics, shared by nearly every codegen pass.
- Risks: many APIs assume SSA or tracked liveness and do not enforce it beyond comments/asserts; use-def lists are intrusive through `MachineOperand`, so manual operand mutation must preserve list integrity; incomplete virtual registers are intentionally dangerous outside brief construction windows.
- Study notes: understand three orthogonal vreg attributes here: register class/bank, low-level type, and use-def head; also study the difference between operand iteration by operand, by instruction, and by bundle.
