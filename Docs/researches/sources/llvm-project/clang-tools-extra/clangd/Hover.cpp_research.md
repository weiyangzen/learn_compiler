# Research: sources/llvm-project/clang-tools-extra/clangd/Hover.cpp

## Purpose
This implementation computes and renders clangd hover information for symbols, macros, include directives, deduced types, expressions, attributes, string literals, record layout, and call arguments. It combines AST inspection, token selection, comments, index data, include-cleaner provider analysis, and markup rendering.

## Important APIs/data structures
- `getHover()` is the public entry point that maps an LSP position to `HoverInfo`.
- Helper families print types, scopes, definitions, template/function parameters, expression values, macro expansions, deduced types, and layout metadata.
- `HoverInfo::present()`, `presentDefault()`, and `presentDoxygen()` render structured hover data as markdown or plain text based on config.
- `maybeAddSymbolProviders()` uses include-cleaner to identify the include that provides a hovered symbol.
- `maybeAddUsedSymbols()` computes which symbols from a hovered include are used directly in the main file.
- `parseDocumentation()` converts plain documentation text into markup paragraphs and inline code spans.

## Control flow
`getHover()` converts the LSP position to a main-file source location, finds spelled tokens touching the cursor, and first handles include-line hovers by returning the resolved path and used symbols. It then checks identifier tokens for macros, `auto`/`decltype` tokens for deduced types, and otherwise builds a right-biased `SelectionTree` to find declarations, expressions, or attributes. Declaration hovers are built with comments, scope, type/signature, evaluated values, definition text, layout data, callee argument info, and provider headers. Macro hovers include definition text, bounded expansion text, and evaluated expansion type/value where possible. The final definition is formatted with clang-format, language-tagged, and given a source range.

Rendering starts with a heading and optional provider, type/signature/value/layout/callee sections, documentation, definition code block, and used-symbol summaries. Doxygen mode parses structured doc commands through `SymbolDocCommentVisitor`; default mode treats docs as paragraphs with simple backtick-code detection.

## Dependencies
The file has broad dependencies: clang AST declarations/expressions/types/comments/layout, clang syntax token buffers, clangd selection/find-target/source-code/config/protocol/markup/index/include-cleaner helpers, clang include-cleaner provider APIs, formatting replacements, LLVM ADTs and formatting utilities.

## Integration points
Hover is exposed through clangd's LSP hover request path. It depends on `ParsedAST` tokens, macros, include structure, pragma includes, heuristic resolver, and optional `SymbolIndex`. It integrates with configuration for AKA types, macro expansion limits, and documentation formatting. Include cleaner integration supplies provider labels and include-line used-symbol summaries.

## Risks
The feature sits on many fragile AST/source-location edges: stale preambles, macro expansions, partially selected expressions, dependent types, unavailable default arguments, and invalid declaration/layout information must be handled conservatively. Constant evaluation can be unsafe for dependent or record values, so it is guarded. Macro expansion text is capped by config to avoid huge hover cards. Provider information depends on include-cleaner ranking and include spelling; incomplete include data may omit or misidentify providers.

## Test/build signals
Tests should cover symbol hover rendering, comments from AST/index, macro definition/expansion/value hovers, include-line hovers, `auto`/`decltype`, string literals, `this`, predefined expressions, layout size/offset/padding, call argument pass info, documentation markdown/doxygen/plain modes, provider display, formatting of definitions, and no-hover cases. Build signals are especially sensitive to clang AST API, token buffer, include-cleaner, and markup API changes.
