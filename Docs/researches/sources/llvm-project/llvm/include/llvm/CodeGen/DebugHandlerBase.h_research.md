# Research: sources/llvm-project/llvm/include/llvm/CodeGen/DebugHandlerBase.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/DebugHandlerBase.h`
- Purpose: shared base for debug-info backends (notably DWARF and CodeView) that tracks live scopes, variable histories, labels, and source locations during assembly emission.
- Important symbols: `DbgVariableLocation` extracts a register/load-chain/fragment location from a debug machine instruction; `DebugHandlerBase` owns `LScopes`, `DbgValues`, `DbgLabels`, `LabelsBeforeInsn`, `LabelsAfterInsn`, and tracks `PrevInstLoc`, `PrologEndLoc`, `EpilogBeginBlock`, `CurMI`.
- Dependencies/integration: extends `AsmPrinterHandler`; uses `DbgEntityHistoryCalculator`, `LexicalScopes`, IR debug metadata, `AsmPrinter`, `MachineModuleInfo`; subclasses implement `beginFunctionImpl/endFunctionImpl`.
- Risks/study notes: label emission is stateful and tied to instruction order; `identifyScopeMarkers` and before/after-label maps are likely subtle around prologue/epilogue and BB sections; `extractFromMachineInstruction` only supports certain DIExpression forms, so unsupported debug locations silently fail extraction.
