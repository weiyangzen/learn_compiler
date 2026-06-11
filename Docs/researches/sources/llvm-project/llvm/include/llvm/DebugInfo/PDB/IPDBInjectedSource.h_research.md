# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBInjectedSource.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/IPDBInjectedSource.h`
Purpose: abstract interface for source blobs injected into a PDB. Important symbols: getters for CRC, file/object/virtual names, compression, and source text. Dependencies/integration: implemented by DIA and native enumerators and surfaced via `IPDBSession::getInjectedSources()`. Risks/study notes: compression interpretation is explicitly producer-dependent except for `0 == no compression`.
