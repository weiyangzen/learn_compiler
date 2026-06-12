# Research: sources/llvm-project/clang-tools-extra/clangd/support/Markup.h

## Purpose

Declares the structured markup model used by clangd to build hover/documentation text before rendering.

## Important APIs and Data Structures

Defines `markup::Block`, `Paragraph`, `Paragraph::Chunk`, `BulletList`, and `Document` with render methods and builders such as `addParagraph()`, `addCodeBlock()`, `addRuler()`, and `append()`.

## Control Flow

Callers build a `Document` from blocks and chunks, then choose `asMarkdown()`, `asEscapedMarkdown()`, or `asPlainText()` for the client capability.

## Dependencies

Depends on LLVM raw streams and standard strings/vectors/memory.

## Integration Points

Integrated with LSP hover, signature/help text, and diagnostics that need formatted user-facing content.

## Risks

The model is intentionally limited; unsupported markdown constructs must be encoded as plain text, inline chunks, lists, or code blocks.

## Test and Build Signals

Signals are compile coverage of hover/documentation users and renderer tests for all block types.
