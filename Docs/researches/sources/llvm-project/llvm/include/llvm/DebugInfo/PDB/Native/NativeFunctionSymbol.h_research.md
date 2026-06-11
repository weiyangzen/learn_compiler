# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeFunctionSymbol.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeFunctionSymbol.h`
Purpose: native raw-symbol subclass for function/procedure records. Important symbols: `NativeFunctionSymbol`, stored `codeview::ProcSym` and `RecordOffset`, plus overrides for dump, address/name/length/RVA/VA queries and inline-frame lookup by VA. Dependencies/integration: wraps CodeView procedure records inside the native symbol model. Risks/study notes: address conversion and scope offset handling are central; inline-frame lookup suggests additional linkage to line/module data not visible here.
