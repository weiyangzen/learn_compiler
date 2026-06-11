# Research: sources/llvm-project/clang/lib/AST/ASTImporterLookupTable.cpp

Source group: `group-004821-7bc49452a466`
Grouped report: `Docs/researches/groups/group-004821-7bc49452a466_research.md`

## `sources/llvm-project/clang/lib/AST/ASTImporterLookupTable.cpp`
- Purpose: builds and maintains an `ASTImporterLookupTable` that maps `(DeclContext, DeclarationName)` to candidate `NamedDecl`s for fast importer-side lookup.
- Important symbols: anonymous `Builder : RecursiveASTVisitor<Builder>`, `add/remove/update/updateForced/lookup/contains`, and special `VisitFriendDecl` / `VisitTypedefNameDecl` hooks that add non-obvious reachable declarations.
- Dependencies/integration: traverses a `TranslationUnitDecl`, indexes normal `NamedDecl`s, record decls reached through typedefs, record fields, and special-cases `va_list` plus enclosing `std` namespace visibility for import.
- Risks/study notes: friend-type handling is intentionally selective and treats typedef/using friends as unindexable because importer does not organize typedef redecl chains; `add(NamedDecl*)` duplicates entries into both `getDeclContext()` and `getRedeclContext()`, so callers moving declarations must use `update`; `dump(DeclContext*)` prints `"empty"` when missing but still dereferences `DCI->second`, which is a visible debug-path bug.
