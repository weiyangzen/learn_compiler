# Research: sources/llvm-project/llvm/lib/Object/ArchiveWriter.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/Object/ArchiveWriter.cpp`
- Purpose: emits archives across GNU/BSD/Darwin/COFF/AIX big/thin variants, including symbol tables, string tables, member headers, COFF EC symbol maps, and large-archive fallback logic.
- Important symbols: `NewArchiveMember`, member/header printers, symbol-table size calculators, `computeMemberData`, `writeSymbolTable`, `writeSymbolMap`, `writeECSymbols`, `writeArchiveToStream`, and top-level `writeArchive`/`writeArchiveToBuffer`.
- Dependencies/integration: depends on `SymbolicFile` introspection to build archive indices, path utilities for thin archives, object-format detection, and `Archive` format enums.
- Risks/study notes: this is one of the densest ABI-sensitive writers in the subset. Key subtleties are Darwin deterministic timestamp uniquing, automatic GNU64/DARWIN64 promotion when offsets exceed 32-bit range, AIX shared-object alignment, and COFF ARM64EC dual-map handling.
