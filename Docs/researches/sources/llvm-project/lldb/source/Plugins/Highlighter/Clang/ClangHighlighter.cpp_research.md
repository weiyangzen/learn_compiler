# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/Clang/ClangHighlighter.cpp

## Purpose
This file implements LLDB's Clang-based syntax highlighter. It tokenizes source text with Clang's raw lexer and emits styled text using LLDB's `HighlightStyle`, including cursor highlighting.

## Important APIs/data structures
The plugin is declared with `LLDB_PLUGIN_DEFINE_ADV(ClangHighlighter, HighlighterClang)`. `ClangHighlighter` owns a keyword `StringSet` filled from `clang/Basic/TokenKinds.def`. The main API is `Highlight(const HighlightStyle &, StringRef line, optional<size_t> cursor_pos, StringRef previous_lines, Stream &result)`. The helper `determineClangStyle` maps Clang token kinds and token text to `HighlightStyle::ColorStyle`.

## Control flow
Construction inserts every Clang keyword spelling into the set. `Highlight` temporarily strips a line ending from the requested line to preserve exact backslash/newline output, combines `previous_lines` and the current line for lexer context, creates Clang diagnostics, file manager, source manager, memory buffer, and lexer, then lexes raw tokens while preserving whitespace. It skips tokens not on the target line, maps token locations to zero-based columns, extracts token text from the original line, applies the selected cursor style once when the cursor falls inside a token, determines syntax style, and writes styled output. It restores the original line ending at the end and falls back to emitting the line if the target line was not found, with an assertion in debug builds.

## Dependencies
This file depends on LLDB plugin, filesystem, language, ANSI/style, and stream utilities; Clang file/source manager, lexer, diagnostics, language options, and token definitions; LLVM string containers and memory buffers; and C++ `std::optional`.

## Integration points
The highlighter registers through `PluginManager` via methods declared in the header. It consumes LLDB's `Highlighter` interface and writes to an LLDB `Stream`, so it can be selected for source display or expression editing where C-family/Clang tokenization is useful.

## Risks
The implementation enables ObjC and C++17 but has a FIXME noting that broader C++ language options should be set, so newer syntax may highlight imperfectly. Preprocessor directives are tracked by a simple `in_pp_directive` boolean and a hash-token heuristic. Cursor highlighting is token-oriented, not grapheme-aware. The full source is rebuilt from `previous_lines + line` for each call, which can be costly for long histories. If source-manager line accounting is wrong, debug builds assert and release builds append unstyled text after the line ending.

## Test/build signals
Tests should cover keywords, identifiers, comments, preprocessor directives, string and numeric literals, operators, braces, cursor selection inside tokens, CRLF/LF/CR preservation, and multi-line context through `previous_lines`. Build signals include compatibility with Clang lexer APIs and plugin registration macros.
