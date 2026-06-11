# Research: sources/llvm-project/llvm/include/llvm/CodeGen/DroppedVariableStatsMIR.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/DroppedVariableStatsMIR.h`
- Purpose: MIR-side dropped-debug-info diagnostics collector that counts `DBG_VALUE` losses across machine optimization passes.
- Important symbols: `DroppedVariableStatsMIR` derives from IR-level `DroppedVariableStats`; main entrypoints are `runBeforePass` and `runAfterPass`; overrides `visitEveryInstruction` and `visitEveryDebugRecord` for `MachineFunction`/`DBG_VALUE` traversal.
- Dependencies/integration: depends on `MachineFunction`, `DroppedVariableStats`, and debug metadata types from the base class; designed to wrap passes and compare before/after variable presence.
- Risks/study notes: header implies whole-function scanning before and after each pass, so compile-time overhead may matter; accuracy depends on `VarID`/`InlinedAts` population rules inherited from the base class.
