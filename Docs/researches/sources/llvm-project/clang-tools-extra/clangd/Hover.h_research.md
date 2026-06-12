# Research: sources/llvm-project/clang-tools-extra/clangd/Hover.h

## Purpose
This header declares the structured hover model and public hover entry point for clangd. It separates semantic hover data from presentation so clients or tests can inspect fields before rendering.

## Important APIs/data structures
- `HoverInfo` stores symbol identity, scopes, provider header, range, kind, documentation, definition, access, type/return type, parameters, template parameters, value, layout size/offset/padding/alignment, callee argument info, pass mode, and used symbol names for includes.
- `HoverInfo::PrintedType` carries a pretty type and optional desugared `AKA` type.
- `HoverInfo::Param` models function/template/macro parameters with type, name, and default.
- `HoverInfo::PassType` describes whether an argument is passed by reference, const reference, or value, and whether conversion occurred.
- `HoverInfo::present(MarkupKind)` renders the structure.
- `parseDocumentation()` exposes lightweight documentation paragraph/code parsing.
- `getHover(ParsedAST&, Position, FormatStyle, SymbolIndex*)` computes hover data at a source position.

## Control flow
Callers request `getHover()` for a parsed AST and position. If hover data exists, they call `present()` with the client-supported markup kind to obtain response text. Internally, the implementation fills fields opportunistically; many optional fields remain unset when not applicable.

## Dependencies
The header depends on clangd `ParsedAST`, LSP `Protocol`, markup support, clang index symbol kinds, format style through the function declaration, and standard optional/string/vector types.

## Integration points
The struct is used by LSP hover handling and unit tests. `UsedSymbolNames` connects include-line hovers to include-cleaner analysis. `CommentOpts` lets rendering parse documentation without requiring the full AST context later.

## Risks
Because `HoverInfo` is a broad presentation contract, adding or changing fields can affect clients, tests, and markdown snapshots. `DefinitionLanguage` defaults to C++ but may be empty for non-code include hovers. Consumers must respect optional fields rather than assuming all hover kinds have type, definition, or documentation.

## Test/build signals
Tests should compare both structured `HoverInfo` fields and rendered markdown/plain text. Header build signals include changes to protocol ranges, markup kinds, clang index symbol kinds, and parsed AST ownership/lifetime expectations.
