# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumInjectedSources.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIAEnumInjectedSources.h`
Purpose: DIA-backed enumerator for injected sources embedded in a PDB. Important symbols: `DIAEnumInjectedSources` and the underlying `IDiaEnumInjectedSources`. Dependencies/integration: implements `IPDBEnumChildren<IPDBInjectedSource>`. Risks/study notes: no header-visible translation logic beyond COM enumeration.
