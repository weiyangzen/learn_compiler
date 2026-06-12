# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Swift/SwiftTreeSitterHighlighter.h

## Purpose
This header declares the Swift Tree-sitter highlighter plugin class.

## Important APIs/data structures
`SwiftTreeSitterHighlighter` derives from `TreeSitterHighlighter`, returns name `"tree-sitter-swift"`, declares plugin lifecycle hooks, and overrides protected `GetLanguage` and `GetHighlightQuery`.

## Control flow
Only default construction/destruction and inline name/plugin-name accessors are present. Parser/query retrieval and plugin registration are implemented in the `.cpp`.

## Dependencies
It includes the generic `TreeSitterHighlighter.h` and `llvm/ADT/StringRef.h`, indirectly depending on Tree-sitter API types through the base class.

## Integration points
The class supplies Swift-specific Tree-sitter assets to the generic LLDB Tree-sitter highlighter and participates in plugin-manager selection.

## Risks
The class assumes the Swift grammar and generated highlight query are available whenever this plugin target is built. There is no language fallback logic in the class itself.

## Test/build signals
Build validation is inclusion by `SwiftTreeSitterHighlighter.cpp`. Runtime tests should confirm `GetName()` and plugin factory selection for `eLanguageTypeSwift`.
