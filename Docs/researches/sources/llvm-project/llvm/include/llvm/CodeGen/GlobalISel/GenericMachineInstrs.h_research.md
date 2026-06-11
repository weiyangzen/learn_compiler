# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GenericMachineInstrs.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GenericMachineInstrs.h`
- Purpose: declares typed wrapper views over `MachineInstr` for generic GlobalISel opcodes.
- Important symbols/configuration: base `GenericMachineInstr`, memory wrappers (`GMemOperation`, `GLoadStore`, `GAnyLoad`, `GAnyStore`), vector/merge wrappers (`GMergeLikeInstr`, `GUnmerge`, `GShuffleVector`), arithmetic/comparison/cast wrappers (`GBinOp`, `GAnyCmp`, `GCastOp`, etc.), and intrinsic/reduction/phi wrappers.
- Dependencies: relies on `MachineInstr`, `MachineMemOperand`, `TargetOpcode`, LLVM IR constants/instruction enums, and `Casting.h` `classof` conventions.
- Integration role: gives GlobalISel code readable, opcode-specific accessors without bespoke operand-index arithmetic scattered throughout passes.
- Risks: wrappers encode fixed operand layouts; misuse on the wrong opcode is only protected by `classof`/caller discipline. This file is API surface, not validation logic.
- Study notes: most wrappers are zero-cost “views”; `classof` functions document the intended opcode families and are useful as a map of generic opcode taxonomy.
