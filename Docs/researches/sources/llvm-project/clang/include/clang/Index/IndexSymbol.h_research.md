# Research: sources/llvm-project/clang/include/clang/Index/IndexSymbol.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Index/IndexSymbol.h`
- Purpose: shared symbol taxonomy and helpers for indexing.
- Important symbols/configuration: enums for `SymbolKind`, `SymbolLanguage`, `SymbolSubKind`, `SymbolProperty`, `SymbolRole`; `SymbolRelation`, `SymbolInfo`; helper APIs for role/property iteration, printing, naming, and symbol classification from `Decl`/`MacroInfo`.
- Integration/risk/study notes: this is the semantic vocabulary consumed by indexing APIs and likely mirrored into external C APIs. The comments call out role-bit mirroring and version sensitivity, so bit assignments are interface-stable data.
