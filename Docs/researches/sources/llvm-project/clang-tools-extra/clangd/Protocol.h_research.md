# Research: sources/llvm-project/clang-tools-extra/clangd/Protocol.h

## Purpose
`Protocol.h` declares clangd's C++ model of the Language Server Protocol and clangd-specific protocol extensions. It defines the request/response payload types, result types, JSON conversion contracts, debug printing hooks, and small utility types shared across clangd features.

## Important APIs/Data Structures
Core primitives include `LSPError`, `URIForFile`, `TextDocumentIdentifier`, `VersionedTextDocumentIdentifier`, `Position`, `Range`, `Location`, `ReferenceLocation`, `TextEdit`, `InsertReplaceEdit`, `TextDocumentEdit`, `WorkspaceEdit`, and `ChangeAnnotation`.

Capability and initialization structures include `ClientCapabilities`, `InitializeParams`, `InitializationOptions`, `ConfigurationSettings`, and `ClangdCompileCommand`. Feature payloads cover diagnostics, code actions, document symbols, workspace symbols, completions, hover, signature help, rename, document highlights, type hierarchy, call hierarchy, inlay hints, references, file status, semantic tokens, inactive regions, selection ranges, document links, folding ranges, memory trees, and AST dumps.

The header declares paired `fromJSON()`/`toJSON()` overloads for protocol types and stream operators for debug/test output. It also specializes `llvm::DenseMapInfo<Range>` and `llvm::format_provider<Position>`.

## Control Flow
This header has little runtime control flow itself; its control role is schema definition. Callers construct typed payloads, parse them from JSON with `fromJSON()`, pass them through clangd services, and emit results through `toJSON()`.

Several structures deliberately simplify or extend the LSP schema. `ClientCapabilities` flattens only the capability bits clangd uses. `CompletionItem` stores `std::variant<TextEdit, InsertReplaceEdit>` to represent LSP's completion edit alternatives. `SelectionRange` uses recursive ownership through `std::unique_ptr`. `SemanticToken`, `SemanticTokensEdit`, and `SemanticTokensOrDelta` keep a typed token representation even though the wire format is a flat integer array.

## Dependencies
The header depends on clangd `URI.h`, `index/SymbolID.h`, `support/MemoryTree.h`, Clang `index::SymbolInfo`, LLVM JSON/raw streams/small vectors, and standard library containers, optionals, variants, and ownership types. Many users include this header as a central protocol vocabulary, so dependency growth has broad compile-time impact.

## Integration Points
Most clangd user-facing features include this header either directly or through their public API. `ClangdLSPServer` binds LSP methods to these parameter/result types. `CodeComplete`, `XRefs`, diagnostics, semantic highlighting, inlay hints, folding ranges, document links, AST dumping, and refactoring tweaks all exchange data using these declarations.

## Risks
Because this is clangd's protocol contract, adding or changing fields affects JSON compatibility and many call sites. `Position::character` is documented as UTF-16 code units, so accidental byte-offset use causes client-visible range bugs. `URIForFile` only models workspace file URIs, not arbitrary links. Some structures are clangd extensions rather than exact LSP mirrors, so assuming standard round-trip behavior can break clients.

There are also ABI/API risks from broad header inclusion. Adding implementation-only dependencies or fields can force wide rebuilds and expose internals. Recursive or optional fields such as type-hierarchy parents/children and selection-range parents need careful ownership and serialization design.

## Test/Build Signals
Build signals include widespread compile failures from declaration/definition mismatches, missing JSON overloads, or changed enum values. Tests should cover JSON shape for every protocol type used on the wire, UTF offset handling through source-code helpers, capability parsing, completion edit variants, semantic token flattening, hierarchy data preservation, and clangd extension fields.
