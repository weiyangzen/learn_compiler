# Research: sources/llvm-project/lldb/unittests/Highlighter/HighlighterTest.cpp

## Purpose
This file tests LLDB syntax highlighter selection and rendering for default, Clang, and optional Tree-sitter Swift/Rust highlighters.

## Important APIs/Data Structures
`HighlighterTest` initializes `FileSystem`, Clang highlighter, optional Swift/Rust Tree-sitter highlighters, default highlighter, and language plugins. Helpers `getName`, `highlightDefault`, `highlightC`, `highlightSwift`, and `highlightRust` exercise `HighlighterManager::getHighlighterFor`. `HighlightStyle` supplies marker strings for token classes such as selected text, identifiers, comments, strings, keywords, braces, operators, and punctuation.

## Control Flow
Selection tests verify language-type and filename-extension dispatch. Default-highlighter tests check pass-through behavior and cursor highlighting. Clang tests cover empty input, literals, strings, unterminated strings, keywords, punctuation, preprocessor directives, newline and backslash preservation, comments, operators, identifiers, and cursor placement inside or around tokens. When Tree-sitter is enabled, Swift and Rust tests cover comments, keywords, strings, scalar literals, identifiers, operators, cursor positions, and Swift closures.

## Dependencies
The file depends on LLDB highlighter plugins, language plugins, FileSystem initialization, `lldb/Host/Config.h` for `LLDB_ENABLE_TREESITTER`, optional Tree-sitter plugin headers, GoogleTest, and standard optional support.

## Integration Points
The tests validate the user-facing syntax highlighting path used by command-line expression input and source/code display. They also ensure filename/language selection routes to the intended plugin.

## Risks
Expected strings are exact and therefore sensitive to tokenization changes, marker nesting, and Tree-sitter grammar updates. Optional Swift/Rust coverage disappears when Tree-sitter is disabled. Some tests intentionally reflect current partial classification, such as Rust scalar/operator cases where not every obvious token is styled.

## Test/Build Signals
Passing tests show highlighter plugin registration, language/file selection, fallback behavior, cursor highlighting, and token marker insertion remain stable for supported languages and build features.
