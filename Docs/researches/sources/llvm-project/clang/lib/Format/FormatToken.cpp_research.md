# Research: sources/llvm-project/clang/lib/Format/FormatToken.cpp

Source group: `group-004909-8603d936dfa5`
Grouped report: `Docs/researches/groups/group-004909-8603d936dfa5_research.md`

## `sources/llvm-project/clang/lib/Format/FormatToken.cpp`
Purpose: implements token-level helper behavior used by the formatter, especially token classification, style-sensitive token predicates, and column-layout logic for comma-separated lists.

- Important symbols/configuration:
  - `getTokenTypeName(TokenType)` maps internal `TokenType` enum values to printable names via `LIST_TOKEN_TYPES`.
  - `FormatToken::isQtProperty`, `isTypeName`, `isTypeOrIdentifier`, `isBlockIndentedInitRBrace`, and `opensBlockOrBlockTypeList` encode style/language-aware token classification rules.
  - Static sorted tables `QtPropertyKeywords` and `CppNonKeywordTypes` provide fast binary-search based recognition of common non-keyword identifiers.
  - `CommaSeparatedList` implements column formatting heuristics:
    - `precomputeFormattingInfos` builds candidate `ColumnFormat`s based on item widths, comments, nesting, `ColumnLimit`, `AlignAfterOpenBracket`, `Cpp11BracedListStyle`, JS array behavior, and `BinPackLongBracedList`.
    - `formatAfterToken` applies the chosen column layout during continuation indentation.
    - `getColumnFormat` selects the widest viable layout under remaining characters.
  - `startsNextParameter` decides whether a token begins a new parameter/argument-like item, with special handling for ctor initializers, proto selectors, and Qt properties.

- Dependencies/integration role:
  - Depends on `ContinuationIndenter` and token metadata from `FormatToken.h`; it is part of the low-level decision layer consumed by the main formatting pass.
  - Feeds style-sensitive behavior into line breaking and alignment without doing source rewriting itself.

- Risks:
  - Token classification is heuristic and style-dependent; incorrect token typing upstream can cascade into bad indentation or wrapping.
  - Column formatting has many guardrails (`few elements`, `separating comments`, nested braced lists, width variance threshold), so small changes can affect many layouts.
  - `isTypeName` supplements lexer keywords with a fixed identifier allowlist; this improves common cases but is inherently incomplete for user-defined/project-local types.

- Study notes:
  - This file is a good entry point for understanding how `FormatToken` metadata influences layout decisions before full line formatting.
  - The `CommaSeparatedList` logic is one of the more concrete examples of clang-format’s cost-model style: generate candidate layouts, reject unstable/ugly ones, then let the indenter consume the chosen plan.
