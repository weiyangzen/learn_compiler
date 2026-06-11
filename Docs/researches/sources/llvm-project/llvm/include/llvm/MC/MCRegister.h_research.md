# Research: sources/llvm-project/llvm/include/llvm/MC/MCRegister.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCRegister.h`
- Purpose and key symbols: compact wrapper for physical register IDs, with explicit numeric ranges for physical regs, stack slots, and virtual regs, plus `DenseMapInfo`/hash support. `MCPhysReg` is a 16-bit alias for physical register tables.
- Integration, risks, study notes: this is the foundational scalar register type used across MC. `MCRegister::from` only accepts `NoRegister` or physical-register values, so generic “all register namespaces” values are not interchangeable with this API despite the comments describing the broader numbering space.
