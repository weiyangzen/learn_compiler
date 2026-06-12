# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/TreeSitterHighlighter.h

## Purpose
This header declares the generic LLDB Tree-sitter highlighter base class used by language-specific Tree-sitter plugins.

## Important APIs/data structures
`TreeSitterHighlighter` derives from `Highlighter` and overrides `Highlight`. Protected pure virtual methods `GetLanguage` and `GetHighlightQuery` must be implemented by subclasses. Private helpers are `GetStyleForCapture`, `HighlightRange`, and `GetTSState`. `HLRange` stores byte ranges and style. Nested `TSState` owns `TSParser *parser` and `TSQuery *query`, deletes copy operations, and provides a boolean validity conversion. `m_ts_state` lazily caches state in a mutable `std::optional`.

## Control flow
The header defines class shape and ownership contracts but leaves substantive control flow to the `.cpp`. The destructor of `TSState` is declared here and implemented out of line to release Tree-sitter resources.

## Dependencies
The header includes `lldb/Core/Highlighter.h`, `lldb/Utility/Stream.h`, `llvm/ADT/StringRef.h`, `<optional>`, and `<tree_sitter/api.h>`.

## Integration points
Language plugins such as Rust and Swift inherit this base class and provide generated parser/query assets. Consumers use instances through LLDB's `Highlighter` interface.

## Risks
`m_ts_state` is mutable and lazily initialized in a const method, so concurrent calls on the same highlighter instance would need external synchronization. The include guard closing comment references an older `LANGUAGE_TREESITTERCOMMON` path, which is harmless but stale.

## Test/build signals
Build validation requires Tree-sitter headers and subclasses implementing both pure virtual methods. Tests should instantiate a concrete subclass and verify state caching, fallback behavior, and highlight output.
