# Research: sources/llvm-project/clang/unittests/AST/ASTImporterFixtures.cpp

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/unittests/AST/ASTImporterFixtures.cpp`
- Purpose: implementation of reusable test fixtures for ASTImporter unit tests, including AST construction, lazy importer creation, shared-state management, virtual file creation, and failure diagnostics.
- Important symbols: `createVirtualFileIfNeeded(...)` injects source buffers into the destination AST’s VFS; `ASTImporterTestBase::TU` owns one source TU plus its importer; `lazyInitImporter`, `import`, `importOrError`, `ImportType`, `getImportedDecl`, `getTuDecl`, `getToTuDecl`, and destructor failure dumps are the main workflow pieces.
- Dependencies: `ASTImporter`, `ASTImporterSharedState`, `ASTUnit`, `tooling::buildASTFromCodeWithArgs`, LLVM VFS/memory buffer APIs.
- Integration role: shared infrastructure behind multiple AST importer test files; ensures imported source locations remain valid in the destination context by mirroring source files into the destination VFS.
- Risks: `createVirtualFileIfNeeded` uses `static_cast` to concrete VFS overlay types, so it assumes a specific filesystem layering; plain `import(...)` swallows import errors and returns null/default type; many invariants are assertion-only.
- Study notes: the fixture deliberately keeps source buffers alive for test lifetime, and `FromTUs` are stored in a `std::list` to avoid moves invalidating AST-owned buffer references.
