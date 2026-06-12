# Research: sources/llvm-project/clang-tools-extra/clangd/ParsedAST.h

## Purpose
This header declares `ParsedAST`, clangd's owned representation of a parsed translation unit. It exposes the AST, preprocessor, diagnostics, tokens, include/macro metadata, and versioning needed by clangd language features.

## Important APIs/Data Structures
The primary API is `ParsedAST::build()`, which constructs an optional `ParsedAST` from filename, parse inputs, compiler invocation, invocation diagnostics, and optional preamble. Accessors expose `ASTContext`, `Sema`, `Preprocessor`, source manager, language options, local top-level declarations, diagnostics, used-byte estimate, includes, main-file macros, pragma marks, token buffer, pragma-includes, parse version, TU path, preamble version, and `HeuristicResolver`. The class owns `CompilerInstance`, `FrontendAction`, token buffer, diagnostics, includes, and caches.

## Control Flow
Clients call `build()` and either get a valid move-only `ParsedAST` or `std::nullopt`. After construction, feature code queries accessors while the underlying `CompilerInstance` and incomplete frontend action keep Clang structures alive. Destruction calls `EndSourceFile()` after detaching the preprocessor so EOF is not sent twice.

## Dependencies
The header depends on clangd diagnostics, compiler, headers, macro collection, preamble, include-cleaner records, path support, Clang frontend/preprocessor APIs, syntax token buffers, and standard containers. It forward-declares Clang `Sema` and `HeuristicResolver`.

## Integration Points
Most clangd features consume `ParsedAST`: inlay hints, selection tree, semantic highlighting, diagnostics, include-cleaner, indexing, hover, navigation, and code actions. `PreambleData` reuse is explicitly modeled so AST clients can distinguish main-file data from preamble-derived data.

## Risks
Consumers must remember that the AST may omit preamble declarations unless deserialized during parsing, and local top-level decls intentionally exclude preamble decls. Tokens also exclude preamble tokens. Lifetime ordering is important: `Preamble` must outlive Clang internals, and `Action`/`Clang` are tightly coupled. Accessors expose mutable Clang structures, so misuse can affect downstream features.

## Test/Build Signals
Tests should cover successful/failed builds, preamble and no-preamble builds, diagnostics aggregation, local top-level decl filtering, token availability, include/macro propagation, destructor behavior, and memory-use reporting. Build signals include Clang frontend lifetime/API changes and include-cleaner record type changes.
