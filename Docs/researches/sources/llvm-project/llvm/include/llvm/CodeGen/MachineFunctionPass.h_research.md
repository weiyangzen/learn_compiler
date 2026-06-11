# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionPass.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionPass.h`
- Purpose: legacy pass-manager adapter for passes that operate on `MachineFunction` while preserving the LLVM IR layer.
- Important symbols: abstract `MachineFunctionPass`, legacy `runOnMachineFunction`, cached property sets `RequiredProperties`, `SetProperties`, `ClearedProperties`, overridden `doInitialization`, `getAnalysisUsage`, `createPrinterPass`, and `runOnFunction`.
- Dependencies/integration: inherits `FunctionPass` but wraps MIR semantics; uses `MachineFunctionProperties` to gate passes and describe postconditions.
- Risks: property caching happens at module initialization, so derived pass implementations should make `getRequiredProperties`/`getSetProperties`/`getClearedProperties` stable; this legacy adapter must also correctly avoid claiming IR mutation.
- Study notes: the key idea is “legacy PM still enters through `FunctionPass`, but the real work is on `MachineFunction` and property bookkeeping.”
