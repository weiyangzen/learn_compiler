# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativePublicSymbol.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativePublicSymbol.h`
Purpose: native raw-symbol subclass for public symbols. Important symbols: `NativePublicSymbol`, stored `codeview::PublicSym32`, and overrides for dump, address/name/RVA/VA queries. Dependencies/integration: wraps public symbol records from the publics stream / symbol record stream. Risks/study notes: public symbols expose only a narrow property set compared with `IPDBRawSymbol`; unsupported getters must be handled by the base implementation elsewhere.
