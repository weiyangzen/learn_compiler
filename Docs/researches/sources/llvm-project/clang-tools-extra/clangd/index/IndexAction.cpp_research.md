# Research: sources/llvm-project/clang-tools-extra/clangd/index/IndexAction.cpp

## Purpose
Implements a Clang frontend action that indexes a translation unit and reports an `IndexFileIn` containing symbols, refs, relations, and include graph data.

## Important APIs/data structures
`IncludeGraphCollector` is a `PPCallbacks` implementation that records include graph nodes and direct include edges. The internal `IndexAction` wraps `SymbolCollector`, include-cleaner `PragmaIncludes`, `index::IndexingOptions`, and a callback. `createStaticIndexingAction()` is the public factory.

## Control flow
`BeginInvocation()` enables comment retention, suppresses warnings, and requests body skipping through the AST consumer. `CreateASTConsumer()` records pragma includes, attaches include graph callbacks, and creates Clang's indexing AST consumer. `EndSourceFileAction()` drains slabs from the collector, attaches the include graph, and invokes the callback. `ShouldTraverseDecl` skips deeply nested declarations and file bodies filtered out by `SymbolCollector::shouldIndexFile()`, except likely forwarding functions needed for indirect constructor refs.

## Dependencies
Depends on AST utilities, include graph definitions, include-cleaner records, `Serialization` for `IndexFileIn`, `SymbolCollector`, and Clang frontend/indexing APIs.

## Integration points
Used for static/background indexing of full translation units. Its output can be serialized, sharded by `FileShardedIndex`, or loaded into `MemIndex`/`Dex`.

## Risks
URI conversion only succeeds for files with real paths. Include graph callbacks can record cycles and self-edges. Body skipping relies on file-filter correctness and can affect reference completeness.

## Test/build signals
Tests should cover include graph node initialization, skipped files, pragma include recording, static-origin defaults, full ref collection, and callback delivery per translation unit.
