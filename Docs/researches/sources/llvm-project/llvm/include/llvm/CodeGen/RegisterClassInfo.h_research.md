# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegisterClassInfo.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegisterClassInfo.h`
Provides dynamic per-function register-class allocation data. Core symbols are `RegisterClassInfo`, cached `RCInfo`, allocation-order queries (`getOrder`, `getNumAllocatableRegs`), subclass/callee-saved/cost helpers, and pressure-set limits; dependencies include `TargetRegisterInfo`, `MachineFunction`, bitvectors, and ABI-exported compute helpers. Integration role: shared runtime view of allocatable regs after reserved/callee-saved adjustments, used heavily by allocators and pressure logic. Risks/study notes: callers must run `runOnMachineFunction` first, cached data is tag-based and lazily recomputed, and reverse-order mode changes allocation order semantics globally for the queried function.
