# Research: sources/llvm-project/clang-tools-extra/clangd/support/Markup.cpp

## Purpose

Implements rendering of clangd markup documents to markdown, escaped markdown, and plain text.

## Important APIs and Data Structures

Key pieces include escaping helpers such as `looksLikeTag()`, `needsLeadingEscape*()`, `renderText()`, block classes `Paragraph`, `Ruler`, `CodeBlock`, `BulletList`, and `Document` rendering methods.

## Control Flow

Paragraphs collect chunks, choose emphasis/code markers, escape markdown or HTML-sensitive text, and normalize line breaks. Documents render child blocks in order, bullet lists render nested documents, and code blocks/rulers render according to output mode.

## Dependencies

Depends on `Markup.h`, clang char info, LLVM string algorithms, raw streams, and STL containers.

## Integration Points

Used by hover, documentation, and LSP responses that need client-compatible markdown or plain text.

## Risks

Markdown escaping is subtle and client-dependent, especially HTML support, code spans, hard line breaks, bullets, and emphasis delimiters.

## Test and Build Signals

Signals are markup unit tests comparing markdown/plaintext output for punctuation, lists, code blocks, HTML-like text, and whitespace normalization.
