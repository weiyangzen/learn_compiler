# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/CollectMacrosTests.cpp

## Purpose

This file tests clangd's collection of macro occurrences from the main file. It verifies that definitions, references, conditional directive uses, unknown macros, and macro-expansion edge cases are represented correctly.

## Important APIs and Data Structures

- `MacroOccurrence` is matched by source range and flags such as `IsDefinition` and `InConditionalDirective`.
- `ParsedAST::getMacros()` returns known macro references keyed by `SymbolID` plus `UnknownMacros`.
- `locateMacroAt()`, `getSymbolID()`, `syntax::spelledIdentifierTouching()`, `sourceLocationInMainFile()`, and `offsetToPosition()` connect annotated source ranges to preprocessor macro identities.
- `llvm::Annotations` payloads mark expected ranges and metadata, e.g. `def` and `condit`.

## Control Flow

The single parameterized-style test loops over annotated source snippets, builds a `TestTU` with C++2b enabled, extracts actual macro references from the AST, and compares each annotation group against `MacroRefs` or `UnknownMacros`. For known macros, it resolves the annotated token through the source manager and preprocessor before computing the expected `SymbolID`.

## Dependencies

The file depends on `AST.h`, `CollectMacros.h`, `SourceCode.h`, `TestTU.h`, clang source locations, LLVM annotations/scoped printing support, and gtest/gmock.

## Integration Points

This is a regression boundary for clangd features that consume main-file macro occurrences, such as highlighting, references, rename-like symbol identity, and diagnostics involving conditional preprocessor branches.

## Risks

Macro identity is sensitive to duplicate definitions, token pasting, and undefined conditional macros. The file explicitly leaves duplicate-definition behavior disabled behind a FIXME. Token concatenation cases assert that generated tokens are not treated as spelled references. Unknown conditional macros must not be forced into normal `SymbolID` buckets.

## Test and Build Signals

Passing tests show that macro occurrence collection preserves ranges and semantic flags for definitions, uses, and conditional directives. Failures may indicate preprocessor callback regressions, source range drift, or incorrect symbol identity computation.
