# Research: sources/llvm-project/clang/include/clang/AST/ASTImporterLookupTable.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTImporterLookupTable.h`
Purpose: importer-specific lookup table that supplements normal C/C++ lookup when AST nodes exist in a `DeclContext` but are not discoverable through standard lookup structures (friends, forward decl edge cases). Core structure is a two-level map `DeclContext* -> DeclarationName -> SmallSetVector<NamedDecl*>`, with `add`, `remove`, `update`, `updateForced`, and `lookup`. Integration role: lets `ASTImporter` decide whether to reuse or create declarations without relying on visibility-oriented lookup. Risks/study notes: comments show this is a correctness workaround, not just a cache; `update` semantics are subtle for temporarily-parented declarations, and there is an explicit FIXME that old redeclaration contexts are not fully handled.
