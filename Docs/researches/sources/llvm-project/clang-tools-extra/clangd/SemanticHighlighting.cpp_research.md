# Research: sources/llvm-project/clang-tools-extra/clangd/SemanticHighlighting.cpp

## Purpose

`SemanticHighlighting.cpp` implements clangd's semantic token extraction for the main file. It classifies AST declarations, references, macro occurrences, template punctuation, Objective-C selectors, deduced types, operators, mutable argument uses, and inactive preprocessor regions into `HighlightingToken` records that can be converted to LSP semantic tokens.

## Important APIs/Data Structures

- Public entry points implemented here: `getSemanticHighlightings()`, `toSemanticTokens()`, `toSemanticTokenType()`, `toSemanticTokenModifier()`, `diffTokens()`, `getInactiveRegions()`, stream operators, and string-to-kind/modifier parsers.
- `HighlightingFilter` applies `Config::current().SemanticTokens.DisabledKinds` and `DisabledModifiers`.
- `HighlightingsBuilder` converts source locations to main-file token ranges through `syntax::TokenBuffer`, stores tokens, tracks extra modifiers by `Range`, resolves conflicts, and optionally inserts inactive-code line tokens.
- `CollectExtraHighlightings` is a `RecursiveASTVisitor` for semantic details not covered by `findExplicitReferences()`.
- Helper classifiers include `kindForDecl()`, `kindForType()`, `scopeModifier()`, `isDefaultLibrary()`, `getHighlightableSpellingToken()`, and conflict-resolution helpers.

## Control Flow

`getSemanticHighlightings()` creates a filter, builds a `HighlightingsBuilder`, traverses the AST for extra highlights, then calls `findExplicitReferences()` to classify declaration/reference name locations. It annotates tokens with declaration/definition, scope, static/readonly/virtual/deprecated/abstract, dependent-name, default-library, and constructor/destructor modifiers. It then adds macro references and unknown macros before `HighlightingsBuilder::collect()` sorts, deduplicates, resolves same-range conflicts, applies extra modifiers, masks disabled modifiers, and inserts inactive-code ranges when requested.

`CollectExtraHighlightings` adds bracket tokens around template argument lists, marks `auto` and `decltype` with deduced underlying type information, highlights overloaded/user-defined operators, tracks non-const reference and pointer arguments, handles dependent names, and provides special Objective-C selector/property handling. `toSemanticTokens()` serializes sorted highlighting tokens into LSP's relative delta format and splits multiline ranges into line-local semantic tokens. `diffTokens()` trims equal prefixes/suffixes and emits a single edit for the changed span.

## Dependencies

This file depends on clangd AST and protocol layers (`ParsedAST`, `FindTarget`, `FindSymbols`, `SourceCode`, `Config`, `Logger`), Clang AST classes and `RecursiveASTVisitor`, `HeuristicResolver`, `syntax::TokenBuffer`, and LLVM containers/utilities. It relies on `computeSymbolTags()`, `findExplicitReferences()`, token range conversion from `SourceCode.cpp`, and macro data stored on `ParsedAST`.

## Integration Points

The output feeds clangd's semantic tokens LSP feature through the token kind/modifier mappings. Configuration can suppress token kinds or modifiers. Macro references and skipped preprocessor ranges come from `ParsedAST::getMacros()`. Conflict handling is tuned for macro argument expansion, broken-code recovery, and heuristic dependent-name resolution. `getInactiveRegions()` is shared with inactive-code styling and depends on skipped ranges collected during preprocessing.

## Risks

Range conversion must avoid macro-body spellings and non-main-file tokens or clients can receive invalid ranges. Same-range conflict resolution can drop tokens when two equally reliable kinds disagree. Template `>>` handling is special-cased and can be confused with shifts. `toSemanticTokens()` assumes sorted, non-overlapping tokens and manually splits multiline ranges. Inactive-code line tokens intentionally replace other tokens on those lines, so off-by-one skipped ranges can hide useful highlighting.

## Test/Build Signals

Build signals include `SemanticHighlighting.cpp` in `clangd/CMakeLists.txt`. Unit coverage is indicated by `SemanticHighlightingTests.cpp` in `clangd/unittests/CMakeLists.txt`. Useful behavioral signals include stable semantic token order, correct LSP token type/modifier names, no invalid main-file ranges from macro expansions, expected inactive-code styling, and no regressions in edits produced by `diffTokens()`.
