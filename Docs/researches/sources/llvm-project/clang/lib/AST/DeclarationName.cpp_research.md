# Research: sources/llvm-project/clang/lib/AST/DeclarationName.cpp

Source group: `group-004829-80c9a0577506`
Grouped report: `Docs/researches/groups/group-004829-80c9a0577506_research.md`

## `sources/llvm-project/clang/lib/AST/DeclarationName.cpp`
- Purpose: implements `DeclarationName`, `DeclarationNameTable`, and `DeclarationNameInfo`, including ordering, printing, storage, and source-location helpers for all supported declaration-name kinds.
- Important symbols: `DeclarationName::compare`, `DeclarationName::print`, `isDependentName`, frontend token info accessors, `DeclarationNameTable` factories for constructors/destructors/conversions/literal operators/deduction guides, and `DeclarationNameInfo` dependency/printing/end-location helpers.
- Dependencies/configuration: depends on `ASTContext` allocation, `IdentifierInfo`, `Selector`, `QualType` and type ordering, OpenMP trait-name demangling helpers, `PrintingPolicy`, and `FoldingSet` uniquing in `DeclarationNameTable`.
- Integration role: provides canonical name identity and display logic used everywhere in the AST, diagnostics, name lookup, and template/deduction-guide handling.
- Risks: name-kind-specific behavior is dense and easy to miss; printing intentionally rewrites some names (notably mangled OpenMP variant identifiers), and location handling for special names depends on optional `TypeSourceInfo`.
- Study notes: focus on the split between stored name identity (`DeclarationName`) and source spelling/location (`DeclarationNameInfo`); deduction-guide and special-member names are the nontrivial cases.
