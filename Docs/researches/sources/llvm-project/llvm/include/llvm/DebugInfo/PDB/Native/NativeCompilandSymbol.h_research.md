# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeCompilandSymbol.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeCompilandSymbol.h`
Purpose: native raw-symbol subclass representing a compiland/module symbol. Important symbols: `NativeCompilandSymbol`, stored `DbiModuleDescriptor`, and overrides for dump, symbol tag, E&C status, lexical parent, library name, and display name. Dependencies/integration: bridges DBI module metadata into the native `PDBSymbolCompiland` model. Risks/study notes: behavior is descriptor-backed rather than CodeView-record-backed, so naming and parentage semantics come from DBI metadata.
