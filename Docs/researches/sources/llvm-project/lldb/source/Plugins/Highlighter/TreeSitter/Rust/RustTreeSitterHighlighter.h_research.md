# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Rust/RustTreeSitterHighlighter.h

## Purpose
This header declares the Rust Tree-sitter highlighter plugin class.

## Important APIs/data structures
`RustTreeSitterHighlighter` derives from `TreeSitterHighlighter`, returns name `"tree-sitter-rust"`, declares plugin lifecycle methods, and overrides protected `GetLanguage` and `GetHighlightQuery`.

## Control flow
The header contains default construction/destruction and inline name/plugin-name accessors. Language selection and query retrieval are implemented in the `.cpp`.

## Dependencies
It includes the generic `TreeSitterHighlighter.h` and `llvm/ADT/StringRef.h`. Through the base header, it depends on Tree-sitter API types.

## Integration points
The class plugs Rust-specific parser/query data into the generic Tree-sitter highlighting engine and registers as an LLDB highlighter plugin.

## Risks
The include guard path mentions `LANGUAGE_TREESITTERCOMMON`, which does not match the file's current Highlighter path. This is harmless for compilation but can confuse maintenance. The class assumes generated Rust parser/query assets are available at build time.

## Test/build signals
Build validation is inclusion by `RustTreeSitterHighlighter.cpp`. Runtime tests should verify `GetName()` and plugin factory selection for `eLanguageTypeRust`.
