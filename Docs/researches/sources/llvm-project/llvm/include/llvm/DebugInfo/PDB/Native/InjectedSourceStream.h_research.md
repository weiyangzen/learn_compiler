# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InjectedSourceStream.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InjectedSourceStream.h`
Purpose: parser/view for the PDB injected-source headerblock stream. Important symbols: `InjectedSourceStream`, stored `MappedBlockStream`, `reload(const PDBStringTable&)`, internal `HashTable<SrcHeaderBlockEntry>`, and iterator exposure. Dependencies/integration: native counterpart to injected-source enumeration, keyed by string-table metadata. Risks/study notes: parsing depends on joining raw entries with external string-table contents; the header shows no defensive filtering beyond `HashTable` load behavior.
