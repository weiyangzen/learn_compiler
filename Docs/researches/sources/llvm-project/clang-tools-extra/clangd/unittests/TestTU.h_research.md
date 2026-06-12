# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestTU.h

## Purpose
This header declares the `TestTU` fixture used to build small clangd translation units in tests. It packages source text, filenames, compile flags, additional files, and parse options behind a simple API.

## Important APIs/Data Structures
`TestTU` stores `Code`, `HeaderCode`, `Filename`, `HeaderFilename`, `AdditionalFiles`, `OverlayRealFileSystemForModules`, `ExtraArgs`, `Index`, `ClangTidyProvider`, and `ParseOpts`. It declares `withCode`, `withHeaderCode`, `inputs`, `build`, `headerSymbols`, `headerRefs`, and `index`.

## Control Flow
Tests construct or use `TestTU::withCode`, mutate fields as needed, then call `build()` for a parsed AST or `index()` for a symbol index. The implementation fills in the filesystem and compile-command details.

## Dependencies
It depends on clangd `ParsedAST`, `Compiler`, `TidyProvider`, `index/Index`, `support/Path`, and standard containers. The implementation in `TestTU.cpp` brings in parser and collector machinery.

## Integration Points
`TestTU` is a primary integration point between concise source snippets and production clangd parsing/indexing. It is used by tests across xrefs, type hierarchy, completion, diagnostics, semantic features, and symbol collection.

## Risks
The fixture's defaults can become implicit assumptions across many tests. Adding fields or changing default filenames/flags may alter include resolution, language mode, module behavior, or symbol URI output.

## Test/Build Signals
Successful compilation of tests using `TestTU.h` validates the API shape. Runtime signals include stable AST builds and expected symbols/refs from helper methods.
