# Research: sources/llvm-project/clang/include/clang/AST/ASTImporter.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTImporter.h`
Purpose: declares `ASTImporter`, Clang’s cross-`ASTContext` import/merge API for types, decls, stmts, source locations, template arguments, and definitions. Important state is the long-lived mapping/error caches (`ImportedTypes`, `ImportedDecls`, `ImportedFromDecls`, `ImportedStmts`, `ImportedFileIDs`, `ImportDeclErrors`, `NonEquivalentDecls`) plus policy knobs like `Minimal` and `ODRHandlingType`. Integration role: this is the central importer surface used by tooling that stitches ASTs together; it depends directly on `ASTImporterSharedState`, structural equivalence, file managers, diagnostics, and a large slice of AST node types. Risks/study notes: error propagation is path-sensitive and cycle-aware (`ImportPathTy`, saved paths, function-decl cycle detector), the comments document invariants more important than the signatures, and subclasses must preserve mapping/error bookkeeping when overriding `ImportImpl`, conflict handling, or completion hooks.
