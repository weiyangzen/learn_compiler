# Research: sources/llvm-project/clang/lib/AST/ASTImporter.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/AST/ASTImporter.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ASTImporter.cpp/chunk-6ecbefaea700-00001-of-00002_research.md` |
| 2 | 262144-408935 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ASTImporter.cpp/chunk-6ecbefaea700-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6ecbefaea700-00001-of-00002`

## `sources/llvm-project/clang/lib/AST/ASTImporter.cpp`

**Purpose:** Implements much of Clang’s `ASTImporter`, responsible for copying AST nodes from one `ASTContext` into another while preserving semantic identity, redeclaration chains, declaration contexts, definitions, source locations, template metadata, and structural equivalence constraints. This chunk covers import machinery for many `Type`, `Decl`, template, Objective-C, and early statement/expression-related helpers.

**Important symbols and mechanisms:**
- `ASTImportError`: LLVM-style error object with `NameConflict`, `UnsupportedConstruct`, and `Unknown`.
- `ASTNodeImporter`: central visitor implementing `TypeVisitor`, `DeclVisitor`, and `StmtVisitor`; most import work is dispatched through `Visit*` methods.
- `import`, `importInto`, `importChecked`: wrappers around `ASTImporter::Import` that normalize error handling.
- `GetImportedOrCreateDecl` / `GetImportedOrCreateSpecialDecl`: required creation path for imported decls; registers source-to-destination mappings immediately and marks new declarations in shared state.
- `ImportDeclParts`, `ImportDeclContext`, `ImportDefinitionIfNeeded`: common declaration import scaffolding.
- `ImportDefinition` overloads for `RecordDecl`, `EnumDecl`, `ObjCInterfaceDecl`, and `ObjCProtocolDecl`.
- `IsStructuralMatch`: uses `StructuralEquivalenceContext` to decide whether an existing destination declaration can be reused.
- `ChildErrorHandlingStrategy`: accumulates child import errors for stricter contexts such as tags while allowing looser behavior for others.
- `FunctionDeclImportCycleDetector`: guards against recursive import loops involving function declarations, especially lambdas and auto return types.

**Dependencies:** Heavily depends on Clang AST internals: declarations, statements, expressions, types, templates, Objective-C AST nodes, source management, diagnostics, `ASTImporterSharedState`, lookup tables, and structural equivalence. LLVM dependencies include `Expected`, `Error`, `SmallVector`, `DenseMap`, `scope_exit`, and support utilities. It also relies on generated `.inc` / `.def` files for builtin, target-specific, and type visitor coverage.

**Integration role:** This file is core AST merge/import infrastructure used by tools that need to move declarations across translation units or AST contexts. The code integrates imported declarations into semantic and lexical `DeclContext`s, updates lookup tables, maps redeclaration chains, imports definitions on demand, and tries to reuse existing compatible declarations in the destination AST rather than duplicating them.

**Notable implementation details:**
- Type importing reconstructs destination `QualType`s through `ASTContext` factories, including builtin, pointer/reference, array, function, template, Objective-C, HLSL, matrix, vector, dependent, and attributed types.
- Declarations are deduplicated by lookup plus structural equivalence where possible.
- Record import preserves field order because layout depends on declaration order.
- Template import handles parameter lists, default arguments, specializations, partial specializations, written template argument locations, and instantiation metadata.
- Function import handles redeclaration chains, template specialization lookup, body import, constructor initializers, overridden methods, default/delete messages, trailing requires clauses, and simplified temporary function types to break import cycles.
- Objective-C import handles interfaces, protocols, categories, implementations, ivars, methods, properties, and property implementations with consistency checks.

**Risks and sharp edges:**
- Many paths intentionally diagnose or return `ASTImportError::NameConflict` on ODR or structural mismatch; behavior depends strongly on lookup and equivalence correctness.
- Several comments mark incomplete behavior: unsupported AST nodes, missing merge of initializer values, exception spec merging, richer conflict handling, and some Objective-C/protocol/property consistency checks.
- Import order is delicate. Some declarations are created before their full type/default/init data is imported to avoid recursion.
- Minimal import mode changes semantics, especially declaration-context population and structural-equivalence mode.
- Some failure paths can leave partially created declarations visible in the destination AST, noted by FIXME comments.
- ABI/layout relevance is high for records: field order preservation and base-class import are explicitly required for correct structure layout.

**Study notes:**
- Start with `ASTNodeImporter` helper methods before individual `Visit*` functions; most visitors follow the same pattern: import context/name/location, look up compatible existing decl, create/register new decl, then import dependent metadata.
- Pay close attention to when the code uses `addDeclToContexts` versus direct `LexicalDC->addDeclInternal`; this controls lookup visibility and lexical ordering.
- For templates, distinguish templated declarations from template declarations and from specializations; each has separate mapping and redeclaration behavior.
- For functions and variables, redeclaration-chain import is explicit: import earlier canonical redecls first, create current decl, then import later redecls.
- Treat this chunk as partial: it ends inside `VisitFunctionTemplateDecl`, so statement/expression visitor implementations and the public `ASTImporter` API methods are not visible here.

### Chunk 2: `chunk-6ecbefaea700-00002-of-00002`

## `sources/llvm-project/clang/lib/AST/ASTImporter.cpp`

Partial chunk covering AST import of C++20 concepts, statements, expressions, attributes, source locations, templates, APValue, and core `ASTImporter` bookkeeping.

**Purpose:** Implements translation of Clang AST nodes from a “from” `ASTContext` into a “to” `ASTContext`. Most visitor methods copy semantic structure by recursively importing child declarations, expressions, types, source locations, and template metadata, then constructing equivalent AST nodes in the destination context.

**Important symbols/configuration:**
- `ASTNodeImporter::Visit*`: node-specific import visitors for `Stmt`, `Expr`, concepts, many C/C++/ObjC statement and expression classes.
- `ASTImporter::Import(...)`: overloaded import entry points for `Decl`, `Stmt`, `Expr`, `Type`, `QualType`, `TypeSourceInfo`, `NestedNameSpecifier`, `TemplateName`, `SourceLocation`, `FileID`, attributes, ctor initializers, base specifiers, `APValue`.
- `GetImportedOrCreateDecl`, `MapImported`, `ImportedDecls`, `ImportedStmts`, `ImportedTypes`, `ImportedFileIDs`: identity/caching machinery preventing duplicate imports.
- `ASTImporterSharedState`, lookup table, `ImportDeclErrors`, `SavedImportPaths`: shared cross-import state, lookup acceleration, and error propagation.
- `ODRHandlingType::Conservative`: default conflict policy; `HandleNameConflict` returns `NameConflict` unless relaxed.
- Concept support includes `VisitConceptDecl`, `VisitRequiresExprBodyDecl`, `VisitImplicitConceptSpecializationDecl`, `VisitRequiresExpr`, and `VisitConceptSpecializationExpr`.

**Dependencies and integration role:**
- Depends heavily on Clang AST classes such as `Decl`, `DeclContext`, `Stmt`, `Expr`, `Type`, `Attr`, `SourceManager`, `FileManager`, `TemplateName`, `APValue`.
- Uses LLVM support types: `Expected`, `Error`, `SmallVector`, `ArrayRef`, `DenseMap`, `scope_exit`, `joinErrors`.
- Integrates with source management by recreating `FileID`s and macro expansion locations in the destination `SourceManager`.
- Integrates with semantic lookup through `ASTImporterLookupTable` when available, with fallback to `noload_lookup` and `localUncachedLookup`.
- Attribute import uses local helper classes `AttrArgImporter`, `AttrArgArrayImporter`, and `AttrImporter`.

**Behavioral notes:**
- Unsupported generic `Stmt`/`Expr` visitors emit diagnostics and return `UnsupportedConstruct`.
- Statement/expression imports generally follow a pattern: import children and locations, bail on accumulated `Error`, allocate destination node in `Importer.getToContext()`.
- After importing an `Expr`, `ASTImporter::Import(Stmt *)` copies value/object kind and dependence bitfields from the source expression.
- `ImportContext` forces definitions for records, enums, ObjC interfaces, and protocols when needed as declaration contexts.
- `Import(Decl *)` handles already-imported declarations, previous failures, partial creation rollback, attribute import, subclass notification via `Imported`, and flag updates.
- `Import(SourceLocation)` decomposes source locations and maps file IDs; `Import(FileID)` handles macro expansions, real files, builtin buffers, and fallback memory-buffer copies.

**Risks / sharp edges:**
- Many constructors require subtle side data: FP features, value category, object kind, dependence, rewritten init expressions, ADL flags, template args, cast paths, source ranges.
- Several comments mark incomplete behavior: trivial `TypeSourceInfo` import, memory buffer reuse, incomplete attribute argument handling, BlockDecl cleanup object support, APValue matrix unsupported.
- Error handling around partially created declarations is complex; comments note remaining AST references may survive failed imports.
- Lookup behavior differs depending on whether `ASTImporterLookupTable` exists; LLDB-specific fallback avoids loading external decls.
- `APValue::MemberPointer` path import appears delicate: it constructs uninitialized destination path and must preserve canonical declarations and element type tracking.
- Attribute default cloning can create invalid references if an attribute has unhandled importable payload.

**Study notes:**
- Start with `ASTImporter::Import(Decl *)`; it explains lifecycle, caching, failure propagation, and shared-state interaction.
- Then study `ASTImporter::Import(Stmt *)` and representative `Visit*` methods to understand the visitor pattern.
- For source fidelity, inspect `Import(SourceLocation)`, `Import(FileID)`, and macro expansion handling.
- For C++ templates/concepts, focus on `VisitDeclRefExpr`, unresolved expressions, `VisitRequiresExpr`, `VisitConceptSpecializationExpr`, `Import(TemplateName)`, and template argument import call sites.
- For correctness-sensitive imports, watch for fields copied outside constructors, especially expression bitfields, FP options, lookup/result-dependence flags, and rewritten/default initializer state.
