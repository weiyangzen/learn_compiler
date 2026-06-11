# Research: sources/llvm-project/clang/include/clang/AST/ASTImporterSharedState.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTImporterSharedState.h`
Purpose: shared mutable state for multiple importers targeting the same destination TU. It currently owns the optional importer lookup table, a destination-side import error map, and a `NewDecls` set used to distinguish freshly created declarations. Integration role: this is the sharing seam between importer instances, especially when importer-specific lookup should be global to the destination TU. Risks/study notes: the header itself notes incomplete encapsulation (`ImportedFromDecls` FIXME); error tracking here is keyed by “to” decls while `ASTImporter` also tracks source-side errors, so consumers need to be clear about which direction they are querying.
