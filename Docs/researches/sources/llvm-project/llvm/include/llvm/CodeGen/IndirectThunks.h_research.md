# Research: sources/llvm-project/llvm/include/llvm/CodeGen/IndirectThunks.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/IndirectThunks.h`
- Purpose: provides reusable infrastructure for inserting and populating machine-level thunk functions, commonly for security mitigations that rewrite indirect control-flow patterns.
- Important symbols: CRTP template `ThunkInserter<Derived, InsertedThunksTy>`, helper `createThunkFunction`, lifecycle hooks (`doInitialization`, `mayUseThunk`, `insertThunks`, `populateThunk`), and wrapper `ThunkInserterPass<...>`.
- Dependencies: mixes IR (`Module`, `IRBuilder`, `FunctionType`) and machine codegen (`MachineFunction`, `MachineModuleInfo`, `MachineFunctionPass`).
- Integration role: lets targets implement late codegen thunk insertion without a separate module pass, while still creating IR/MF stubs that later machine passes can see and populate.
- Risks/invariants: derived classes must honor naming via `getThunkPrefix`, create thunks exactly once as needed, and tolerate the two-phase lifecycle where a thunk IR/MF exists before its machine body is populated. Newly created thunk MFs are marked `NoVRegs`.
- Study notes: this header is mostly framework. The key design idea is deferred thunk population within a `MachineFunctionPass`, avoiding full-module late serialization.
