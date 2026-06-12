# Research: sources/llvm-project/clang-tools-extra/clangd/index/IndexAction.h

## Purpose
Declares the static-indexing frontend-action factory. This is the public entry point for producing `IndexFileIn` data from translation units.

## Important APIs/data structures
The header forward-declares `IndexFileIn` and declares `createStaticIndexingAction(SymbolCollector::Options, std::function<void(IndexFileIn)>)`.

## Control flow
Callers configure a subset of `SymbolCollector::Options`, pass a callback, and receive a `FrontendAction`. The comments specify that include paths are always collected, references are collected and counted, and unknown origins default to static.

## Dependencies
Depends on `SymbolCollector.h` and Clang `FrontendAction`. It intentionally avoids exposing implementation classes such as `IncludeGraphCollector`.

## Integration points
Used by tools that run clangd indexing through Clang's frontend pipeline. The callback output plugs into serialization and index-loading paths.

## Risks
Only a subset of options is respected, so callers expecting arbitrary `SymbolCollector::Options` behavior may be surprised. Callback ownership must account for move-only `IndexFileIn`.

## Test/build signals
Tests should verify the factory compiles with frontend action consumers and that option overrides documented here match the implementation.
