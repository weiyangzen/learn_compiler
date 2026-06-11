# Research: sources/llvm-project/clang/tools/libclang/CXIndexDataConsumer.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CXIndexDataConsumer.cpp`
- Purpose: implements the libclang indexing consumer that translates Clang indexing callbacks into the C indexing callback API.
- Important symbols: `IndexingDeclVisitor`, `CXIndexDataConsumer::handleDeclOccurrence`, `handleReference`, `handle*` methods for functions/tags/ObjC/templates/concepts, `ObjCProtocolListInfo`, `AttrListInfo`, `CXXBasesListInfo`, `getEntityInfo`, `getRefCursor`, `markEntityOccurrenceInFile`.
- Dependencies: Clang indexing APIs (`clang::index`), AST declarations/attrs/templates, `CXCursor`/`CXFile` helpers, diagnostics, `ASTUnit`, symbol info/USR generation.
- Integration role: this is the semantic translation hub for libclang indexing: it classifies declarations/references, assembles `CXIdx*Info` structures, tracks client containers/files/entities, suppresses duplicate refs when requested, and forwards diagnostics.
- Risks: behavior is stateful and policy-heavy: implicit-decl filtering, function-local suppression, reference de-duplication by file/entity, ObjC forward-decl special cases, and template/container normalization all affect callback output; many paths depend on `SourceLocation` being mappable to a real source file.
- Study notes: to understand indexing output, trace `handleDeclOccurrence` first, then `handleDecl`/`handleReference`, then helper normalization like `getEntityDecl`, `getEntityInfo`, and `getRefCursor`.
