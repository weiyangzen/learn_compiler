# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DebugHandlerBase.cpp

Source group: `group-006270-9b65b0e1e917`
Grouped report: `Docs/researches/groups/group-006270-9b65b0e1e917_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DebugHandlerBase.cpp`
- Purpose: shared debug-emission scaffolding for format-specific handlers; manages lexical scopes, instruction labels, variable history, and function/module lifecycle.
- Important symbols:
  - `DbgVariableLocation::extractFromMachineInstruction`: parses simple register/offset/deref/fragment debug expressions into a compact form.
  - `beginModule`, `beginFunction`, `beginInstruction`, `endInstruction`, `endFunction`: lifecycle hooks used by derived handlers.
  - `identifyScopeMarkers`, `requestLabelBeforeInsn/AfterInsn` usage, `getLabelBeforeInsn/getLabelAfterInsn`: label-management layer.
  - `getBaseTypeSize`, `isUnsignedDIType`: shared type helpers used during constant/debug-value emission.
  - `TrimVarLocs` option: optional pruning of location ranges outside lexical scope.
- Dependencies:
  - Uses `AsmPrinter`, `MachineModuleInfo`, `LexicalScopes`, `DbgEntityHistoryCalculator`, `MachineInstr`, LLVM debug metadata.
- Integration role:
  - Central coordination point: gathers lexical scopes, computes variable histories, requests labels, and then delegates actual emission to virtual `beginFunctionImpl` / `endFunctionImpl`.
  - Both DWARF and CodeView logic rely on its label-placement and scope-tracking invariants.
- Risks / edge cases:
  - `extractFromMachineInstruction` only supports a narrow DIExpression subset; unsupported expressions return `nullopt`.
  - Argument-label special-casing rewrites start labels to function entry for visibility; comments note constraints around register-described fragments.
  - Many invariants are stateful (`PrevLabel`, `CurMI`, label maps) and sensitive to correct lifecycle ordering.
- Study notes:
  - Read this before `CodeViewDebug.cpp`; it explains where `DbgValues`, labels, and lexical scopes come from.
  - The label-placement policy is essential for understanding later line-table and range emission correctness.
