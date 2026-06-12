# Research: sources/llvm-project/clang-tools-extra/clangd/SemanticHighlighting.h

## Purpose

`SemanticHighlighting.h` declares clangd's semantic highlighting model and conversion APIs. It defines clangd-specific token kinds and modifiers, the internal `HighlightingToken` representation, and functions used to produce LSP semantic token streams and inactive-region ranges.

## Important APIs/Data Structures

- `enum class HighlightingKind` defines token categories such as variables, functions, methods, classes, concepts, macros, operators, brackets, labels, and `InactiveCode`.
- `enum class HighlightingModifier` defines bitfield modifiers such as declaration, definition, deprecated, deduced, readonly, static, dependent-name, default-library, mutable-reference/pointer use, constructor/destructor, user-defined, and scope modifiers.
- `struct HighlightingToken` stores `Kind`, a 32-bit `Modifiers` mask, and an LSP `Range`; `addModifier()` sets a modifier bit.
- API declarations include `getSemanticHighlightings()`, `toSemanticTokens()`, `toSemanticTokenType()`, `toSemanticTokenModifier()`, `diffTokens()`, `getInactiveRegions()`, and parsing/printing helpers for kinds and modifiers.

## Control Flow

Callers request internal `HighlightingToken` objects from a `ParsedAST`, optionally including inactive-region markers. The tokens can then be serialized with `toSemanticTokens()` for LSP responses, and previous/new token arrays can be compared with `diffTokens()` for incremental semantic-token updates. Token kind and modifier names are exposed through mapping helpers for protocol legends and configuration.

## Dependencies

The header depends on clangd `Protocol.h` for `Range`, `SemanticToken`, and `SemanticTokensEdit`, LLVM `StringRef`, and `raw_ostream`. It forward declares `ParsedAST` to avoid pulling AST internals into callers that only need the semantic-token API.

## Integration Points

This header is the contract between clangd AST parsing and LSP semantic token publication. It also forms the vocabulary used by clangd configuration for disabling semantic token kinds/modifiers and by tests that assert internal highlighting behavior.

## Risks

The modifier bitfield is limited to fewer than 32 modifiers, guarded by a static assertion. Reordering or inserting enum values can affect LSP legend indices and serialized token compatibility. `InactiveCode` is deliberately modeled as a token kind even though it represents a line style, so consumers must understand that special case.

## Test/Build Signals

Build signals include inclusion by `SemanticHighlighting.cpp` and clangd semantic token call sites. Unit coverage is indicated by `SemanticHighlightingTests.cpp`. Compatibility signals include stable enum-to-string mappings, valid modifier masks, sorted/equatable `HighlightingToken` behavior, and LSP clients receiving token types/modifiers matching the advertised legend.
