# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SemanticHighlightingTests.cpp

## Purpose

This file tests clangd semantic token generation and conversion. It verifies token kinds, modifiers, scope modifiers, macro/header behavior, Objective-C/system-library classification, LSP semantic-token encoding, token diffs, multiline token splitting, and config-based filtering.

## Important APIs/Data Structures

- `getSemanticHighlightings(AST, IncludeInactiveRegionTokens)` produces clangd `HighlightingToken` values.
- `HighlightingToken`, `HighlightingKind`, and `HighlightingModifier` represent semantic token type, modifiers, and source range.
- `toSemanticTokens` converts clangd tokens to LSP `SemanticToken` delta encoding.
- `diffTokens` produces incremental semantic token edits.
- `Config::SemanticTokens.DisabledKinds` and `DisabledModifiers` are used to filter output.
- Helpers `annotate`, `checkHighlightings`, and `tokens` convert between annotated source and token vectors.

## Control Flow

`checkHighlightings` strips annotation markup, builds a `TestTU` with C++20 and Objective-C++ enabled, optionally adds extra files and compiler arguments, obtains semantic highlightings, masks selected modifiers, and compares the re-annotated output with the original test string.

`GetsCorrectTokens` is a large regression matrix for declarations, definitions, references, templates, aliases, constructors/destructors, operators, enums, namespaces, member access, deduced types, non-type template parameters, macro definitions/uses, structured bindings, default-library/system symbols, Objective-C categories/properties, deprecated symbols, override/final, explicit specializations, new/delete, casts, nested template brackets, concepts, labels, pointer-to-member expressions, dependent names, and forwarded typedefs.

Separate tests isolate scope modifiers, LSP token delta encoding, diff calculation, multiline-token splitting into per-line LSP tokens, and semantic-token filtering through config.

## Dependencies

The file depends on clangd `SemanticHighlighting.h`, `Protocol.h`, `SourceCode.h`, `Config.h`, `TestTU.h`, LLVM string/range utilities, `ScopedPrinter`, and gmock. Many cases rely on Clang AST semantic classification and clangd's token/range conversion.

## Integration Points

The suite sits between Clang AST classification, clangd semantic highlighting, LSP semantic token encoding, configuration, macro/header handling, and source-code position conversion. It also guards how default-library/system-header symbols are marked, which affects editor theming and client-visible semantic token modifiers.

## Risks

- The broad annotated-source table is sensitive to Clang AST changes and to semantic-token taxonomy changes.
- Scope modifiers are intentionally masked in most tests and checked separately; regressions can be missed if they affect masked modifiers outside the dedicated cases.
- Macro-generated tokens can share ranges or conflicting kinds; the suite encodes clangd's conflict resolution policy.
- Multiline token splitting and delta encoding depend on correct position/offset conversion for all configured encodings.

## Test/Build Signals

Passing tests indicate that clangd produces stable semantic highlighting for common and edge C++/Objective-C++ constructs and that its LSP semantic-token conversion remains compatible with expected delta and diff semantics. Failures point to classification, range conversion, config filtering, or LSP encoding regressions.
