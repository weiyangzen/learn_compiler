# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolFuncDebugStart.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolFuncDebugStart.h`
Typed wrapper for function-start debug-boundary records. Like `FuncDebugEnd`, it exposes location data and selected function attributes. Dependencies and role mirror the end-marker type. Risk/study note: clients should treat start/end markers symmetrically but separately from code-range ownership.
