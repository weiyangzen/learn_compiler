# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeExeSymbol.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeExeSymbol.h`
Purpose: native raw-symbol subclass for the global EXE/root symbol. Important symbols: `NativeExeSymbol`, stored `DbiStream*`, override of `findChildren(PDB_SymType)`, and getters for age, symbols filename, GUID, C-type presence, and private-symbol presence. Dependencies/integration: acts as the authority/root object for top-level PDB symbol queries in the native backend. Risks/study notes: the EXE symbol delegates heavily to DBI/info streams, so backend initialization order matters.
