# Research: sources/llvm-project/clang-tools-extra/clangd/SymbolDocumentation.cpp

## Purpose

`SymbolDocumentation.cpp` implements conversion from Clang/Doxygen comment ASTs or raw documentation strings into clangd markup and string summaries. It supports hover and completion-style consumers that need structured brief, detailed, parameter, template-parameter, return, and retval documentation.

The implementation also preprocesses markdown-like raw documentation so Clang's Doxygen parser can handle common fenced code blocks and inline code spans more usefully.

## Important APIs/Data Structures

- `SymbolDocCommentVisitor::preprocessDocumentation()`: converts raw documentation into synthetic `///` Doxygen comments, rewrites fenced code blocks to `@code`/`@endcode`, and escapes Doxygen markers inside inline code spans.
- `SymbolDocCommentVisitor::visitBlockCommandComment()`: categorizes `brief`, `return(s)`, `retval`, and other block commands.
- `briefToMarkup()`, `returnToMarkup()`, `parameterDocToMarkup()`, `templateTypeParmDocToMarkup()`, `detailedDocToMarkup()`, `retvalsToMarkup()`: emit structured `markup` output.
- `parameterDocToString()` and `templateTypeParmDocToString()`: emit plain string forms for parameter documentation.
- `ParagraphToMarkupDocument`: converts paragraph children, inline commands, and HTML tags into `markup::Paragraph`.
- `ParagraphToString`: emits a textual representation of paragraph contents.
- `BlockCommentToMarkupDocument`: converts block, verbatim block, verbatim line, note/warning, list, details, code, and retval commands into `markup::Document`.

## Control Flow

When constructed from a `FullComment`, `SymbolDocCommentVisitor` simply visits each parsed block. When constructed from raw documentation, it first calls `preprocessDocumentation()`, builds a mock `SourceManager`, installs an ignoring diagnostics consumer, runs Clang's comment lexer/parser/sema, and visits the resulting full comment. If no explicit brief command was seen, the first free paragraph becomes the brief.

Visitor methods categorize documentation by command type. Brief and return commands are stored specially, `retval` commands with one argument are collected, parameters/template parameters are keyed by written parameter name, and other paragraphs/block commands are stored by `CommentPartIndex` so detailed documentation can preserve original order while still pulling special sections out.

Markup conversion recursively visits comment nodes. Inline render kinds map to code, bold, emphasized, or reconstructed command text. Doxygen list commands become bullet lists, note/warning commands become headed paragraphs, `@code` blocks become markdown-style code blocks with best-effort language extraction, and unhandled commands are preserved as bold command markers plus arguments.

## Dependencies

The file depends on `SymbolDocumentation.h`, clangd `support/Markup`, Clang AST comment classes, comment command traits, comment visitors, LLVM string utilities, and dense maps.

Raw-document parsing also relies on the constructor logic in the header, which uses Clang comment lexer/parser/sema and a mock source manager.

## Integration Points

- Hover and code completion documentation rendering consume `SymbolDocCommentVisitor`.
- `markup::Document` and `markup::Paragraph` provide the downstream rendering abstraction for Markdown/plaintext output.
- Clang comment command IDs define which Doxygen commands receive special handling.
- Raw symbol documentation, such as indexed documentation strings, can be reparsed through the raw-string constructor.

## Risks

- Markdown preprocessing is heuristic. Inline code spans toggle on backticks and can mis-handle complex markdown nesting.
- Fenced code block support is a workaround around Clang's Doxygen parser and may diverge from full Doxygen markdown behavior.
- Raw documentation is parsed through a mock file and ignored diagnostics, so malformed docs degrade silently.
- Parameter maps use names as written; mismatches in spelling or anonymous parameters produce missing docs.
- Detailed documentation ordering depends on `CommentPartIndex` bookkeeping across free paragraphs and block commands.

## Test/Build Signals

Tests should cover brief fallback, explicit brief/return/retval commands, parameter and template parameter lookup, markdown fenced code blocks with languages, inline code escaping of `@` and `\\`, HTML tag preservation, list commands, note/warning headings, verbatim blocks/lines, and raw malformed documentation.

Build failures here usually indicate drift in Clang comment AST/command APIs or clangd markup interfaces.
