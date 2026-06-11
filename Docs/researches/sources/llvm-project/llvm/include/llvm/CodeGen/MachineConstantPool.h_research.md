# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineConstantPool.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineConstantPool.h`
- Purpose: declares the per-`MachineFunction` constant pool abstraction used when constants cannot stay as direct instruction operands and must be materialized in memory via constant-pool indexes.
- Important symbols: `MachineConstantPoolValue` is the target-specific extension point with size, CSE identity, reuse lookup, and printing hooks; `MachineConstantPoolEntry` is a tagged union of `Constant*` vs `MachineConstantPoolValue*` plus `Align`; `MachineConstantPool` owns the entry vector, overall `PoolAlignment`, a `DenseSet` tracking machine CPVs sharing entries, and the `DataLayout`.
- Dependencies/integration: depends on LLVM IR `Constant`, `Type`, `DataLayout`, `SectionKind`, `Align`, and is referenced indirectly through `MO_ConstantPoolIndex` machine operands during MIR/code emission.
- Risks: union/tag discipline is manual; target-specific `MachineConstantPoolValue` implementations must make `getExistingMachineCPValue` and `addSelectionDAGCSEId` consistent or entry sharing/CSE can go wrong; relocation and section classification are conservative APIs and easy backend footguns.
- Study notes: track the split between generic IR constants and target-defined pool values; `MachineConstantPool` lifetime is function-scoped and layout decisions are deferred until assembly/object emission phases.
