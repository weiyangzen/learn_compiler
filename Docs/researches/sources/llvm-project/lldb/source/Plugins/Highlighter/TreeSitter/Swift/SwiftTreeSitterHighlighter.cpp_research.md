# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Swift/SwiftTreeSitterHighlighter.cpp

## Purpose
This file implements the Swift-specific Tree-sitter highlighter wrapper for LLDB. It connects the generic Tree-sitter highlighting engine to the generated Swift parser and Swift highlight query.

## Important APIs/data structures
The plugin uses `LLDB_PLUGIN_DEFINE_ADV(SwiftTreeSitterHighlighter, HighlighterTreeSitterSwift)`. It declares `extern "C" const TSLanguage *tree_sitter_swift();`, implements `GetLanguage`, `GetHighlightQuery`, `CreateInstance`, `Initialize`, and `Terminate`, and reads the generated `highlight_query` from `HighlightQuery.h`.

## Control flow
`GetLanguage` returns the generated Swift language. `GetHighlightQuery` returns the generated query string. `CreateInstance` returns a new highlighter for `lldb::eLanguageTypeSwift` and null for other languages. Plugin lifecycle methods register and unregister the factory.

## Dependencies
The file depends on `SwiftTreeSitterHighlighter.h`, generated `HighlightQuery.h`, `lldb/Target/Language.h`, the generated `tree-sitter-swift` library, and LLDB plugin infrastructure.

## Integration points
This is the language-specific adapter selected by LLDB for Swift syntax highlighting. All parsing, query execution, and styling behavior is inherited from `TreeSitterHighlighter`.

## Risks
If the generated query header or `tree_sitter_swift()` symbol is missing, the plugin fails to compile or link. The factory is strict about language type, so callers must classify Swift sources correctly.

## Test/build signals
Build validation includes linking against the generated Swift grammar. Runtime tests should verify factory behavior for Swift and non-Swift language values and basic highlighting of Swift syntax.
