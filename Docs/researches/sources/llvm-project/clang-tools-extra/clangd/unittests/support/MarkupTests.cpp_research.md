# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/MarkupTests.cpp

## Purpose
This file tests clangd's markup rendering utilities. It validates conversion of structured markup to escaped markdown, raw markdown, and plain text for hover/documentation output.

## Important APIs/data structures
Key types are `markup::Paragraph`, `Document`, and `BulletList`. Important methods include `appendText`, `appendCode`, `appendSpace`, `appendBoldText`, `appendEmphasizedText`, `addParagraph`, `addCodeBlock`, `addRuler`, `addHeading`, `addBulletList`, `asEscapedMarkdown`, `asMarkdown`, and `asPlainText`.

## Control flow
Tests build paragraphs and documents incrementally, render them in all supported formats, and compare exact strings. Coverage includes markdown escaping for punctuation, code spans, code fences, headings, rulers, HTML-like text, autolinks, lists, emphasis, entities, links, whitespace collapsing, visual line breaks, bold/emphasis, document separators, rulers, headings, code blocks, and nested bullet lists.

## Dependencies
It depends on `support/Markup.h`, LLVM string utilities, Clang LLVM support aliases, and gtest/gmock.

## Integration points
Markup rendering feeds LSP hover, completion documentation, and other user-visible clangd text. The tests encode how clangd avoids accidental markdown interpretation while preserving intentional markdown when requested.

## Risks
Escaping changes can introduce malformed hovers, unintended links/headings/lists, broken code fences, or plain-text regressions. Whitespace behavior is also sensitive because rendered markdown and plain text intentionally differ.

## Test/build signals
Passing indicates exact rendered strings match expectations for escaped markdown, raw markdown, and plain text across common documentation constructs.
