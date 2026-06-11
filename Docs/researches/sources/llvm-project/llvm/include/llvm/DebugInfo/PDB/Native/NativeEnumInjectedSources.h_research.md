# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumInjectedSources.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumInjectedSources.h`
Purpose: native enumerator over injected sources stored in a PDB. Important symbols: `NativeEnumInjectedSources`, references to `PDBFile`, `InjectedSourceStream`, `PDBStringTable`, and iterator state `Cur`. Dependencies/integration: native implementation of `IPDBSession::getInjectedSources()`. Risks/study notes: iterator stability depends on the underlying `InjectedSourceStream` and string table remaining alive.
