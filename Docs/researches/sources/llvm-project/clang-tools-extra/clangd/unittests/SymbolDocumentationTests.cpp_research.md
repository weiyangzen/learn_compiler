# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SymbolDocumentationTests.cpp

## Purpose
This file tests conversion of clangd symbol documentation into markup. It focuses on Doxygen-style commands, return-value documentation, fenced code blocks, markdown code blocks, markdown code spans, escaping, and separation rules that affect hover/completion documentation rendering.

## Important APIs/Data Structures
The main API under test is `markup::Documentation::fromDoxygen()` and its conversion to markup text. Test data uses raw string literals containing Doxygen comments and expected markdown-like output. The gtest cases are `SymbolDocumentation.DetailedDocToMarkup`, `RetvalCommand`, `DoxygenCodeBlocks`, `MarkdownCodeBlocks`, `MarkdownCodeBlocksSeparation`, and `MarkdownCodeSpans`.

## Control Flow
Each test constructs documentation text, feeds it through the documentation conversion helper, and compares the emitted markup with expected strings. The larger tests enumerate related examples for language tags, C++ fences, Python blocks, tildes, backticks, inline code, and paragraph boundaries so formatter behavior is checked as a matrix.

## Dependencies
The file depends on clangd's symbol-documentation/markup implementation, LLVM string utilities through included headers, and gtest assertions. It does not build full ASTs; the test surface is the documentation parser/renderer.

## Integration Points
The tested conversion is used by clangd features that show indexed or AST-derived documentation to clients, especially hover and completion. It sits between clang comments/Doxygen text and LSP-facing markup, so it protects editor-visible formatting.

## Risks
Exact string expectations make this file sensitive to whitespace, fence selection, escaping, and markdown dialect changes. Doxygen command support can regress silently if new commands are parsed but not rendered consistently, and code-block handling can break when input already contains nested backticks or tildes.

## Test/Build Signals
Useful signals are successful compilation of the documentation tests and exact equality passing for every expected markup string. Failures typically show as small diffs in paragraph spacing, code-fence language tags, inline-code escaping, or command rendering.
