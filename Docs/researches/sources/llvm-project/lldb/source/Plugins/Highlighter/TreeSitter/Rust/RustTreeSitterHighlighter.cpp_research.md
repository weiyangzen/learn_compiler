# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Rust/RustTreeSitterHighlighter.cpp

## Purpose
This file implements the Rust-specific Tree-sitter highlighter wrapper for LLDB. It connects the generic `TreeSitterHighlighter` base class to the generated Rust parser and Rust highlight query.

## Important APIs/data structures
The file declares `extern "C" const TSLanguage *tree_sitter_rust();`, defines the plugin with `LLDB_PLUGIN_DEFINE_ADV(RustTreeSitterHighlighter, HighlighterTreeSitterRust)`, implements `GetLanguage`, `GetHighlightQuery`, `CreateInstance`, `Initialize`, and `Terminate`. The query string comes from generated `HighlightQuery.h` as `highlight_query`.

## Control flow
`GetLanguage` returns the generated Rust Tree-sitter language. `GetHighlightQuery` returns the embedded query. `CreateInstance` returns a new highlighter only for `lldb::eLanguageTypeRust`; otherwise it returns null. Plugin lifecycle methods register and unregister the factory with `PluginManager`.

## Dependencies
The file depends on `RustTreeSitterHighlighter.h`, generated `HighlightQuery.h`, `lldb/Target/Language.h`, the generated `tree-sitter-rust` library, and LLDB plugin infrastructure.

## Integration points
This wrapper is the language-specific factory used by LLDB's highlighter selection for Rust. The actual parsing and range styling are inherited from `TreeSitterHighlighter`.

## Risks
If `HighlightQuery.h` is stale or missing, the plugin will not compile. If the generated parser function name changes, `GetLanguage` will fail to link. Returning null for non-Rust is correct but requires the plugin manager to try other highlighters.

## Test/build signals
Build validation includes linking against `tree_sitter_rust`. Runtime tests should check factory behavior for Rust and non-Rust languages and highlight a Rust snippet through the generic Tree-sitter path.
