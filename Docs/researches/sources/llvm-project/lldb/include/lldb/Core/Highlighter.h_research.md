# Research: sources/llvm-project/lldb/include/lldb/Core/Highlighter.h

## Purpose
`Highlighter.h` defines source-code highlighting interfaces for LLDB. It describes token styles, plugin highlighters, and a manager that selects and caches a highlighter by language and path.

## Important APIs/Data Structures
`HighlightStyle` groups `ColorStyle` values for selected text, identifiers, literals, keywords, comments, punctuation, brackets, operators, and preprocessor directives. `ColorStyle` stores prefix/suffix strings and applies them around token text. `Highlighter` is a `PluginInterface` with `GetName` and `Highlight` methods. `HighlighterManager` caches highlighters in a mutex-protected `DenseMap<LanguageType, unique_ptr<Highlighter>>`.

## Control Flow
Callers choose a style, request a highlighter through `HighlighterManager::getHighlighterFor`, and invoke `Highlight`. The highlighter writes annotated text to a `Stream` or returns a string through the convenience overload. Previous lines can be passed for multi-line lexical context and cursor position can select a token.

## Dependencies
The header depends on `PluginManager`, `Stream`, LLDB language enums, LLVM `StringRef`, and a custom `DenseMapInfo<lldb::LanguageType>`.

## Integration Points
Source display, REPL/editline input, and command output can share the same token-highlighting plugins. Highlighter plugins are registered through `PluginManager`.

## Risks
Color styles are raw prefix/suffix strings; consumers must ensure terminal capability and reset behavior. Manager caching is mutable and mutex-protected, so highlighter implementations should be safe for reuse.

## Test/Build Signals
Tests should cover empty/no-op highlighters, vim-style construction, cursor selection, language/path fallback, and concurrent manager lookup. Build failures can follow plugin callback or `LanguageType` enum changes.
