# Research: sources/llvm-project/clang/include/clang/AST/ExternalASTMerger.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/ExternalASTMerger.h`
- Purpose: declares an `ExternalASTSource` implementation that merges declarations and types from multiple source `ASTContext`/`FileManager` pairs into one target AST.
- Important symbols: `ImporterVector` owns one `ASTImporter` per source; `OriginMap` records `DeclContext` provenance overrides; `ImporterSource` models source context, file manager, origin overrides, temporary lifetime, and upstream merger chaining; `SharedState` is shared across all importers targeting the same TU.
- Dependencies/configuration: built on `ASTImporter`, `ASTImporterSharedState`, and `ExternalASTSource`. Logging is optional through `llvm::raw_ostream *LogStream`, with `LoggingEnabled()` defined as `LogStream != &llvm::nulls()`.
- Integration role: serves lazy cross-AST lookup/completion requests (`FindExternalVisibleDeclsByName`, lexical decls, type completion) and propagates/forwards origin information when merged ASTs themselves import from other merged ASTs.
- Risks: correctness depends on accurate `Origins` bookkeeping when name lookup would otherwise find the wrong `DeclContext`; removing sources can leave incomplete contexts if callers do not manage lifetimes carefully. Multiple importers sharing one target make duplicate-source avoidance and importer selection important invariants.
- Study notes: follow `MaybeRecordOrigin`, `ForceRecordOrigin`, and `ForEachMatchingDC` when studying lookup behavior; the header explicitly documents the three origin-resolution cases that drive the design.
