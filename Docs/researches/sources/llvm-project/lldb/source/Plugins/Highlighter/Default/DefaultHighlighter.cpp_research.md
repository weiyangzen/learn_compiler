# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/Default/DefaultHighlighter.cpp

## Purpose
This file implements LLDB's default highlighter. It does not perform syntax coloring; it only applies the selected style to the character under the cursor when a valid cursor position is provided.

## Important APIs/data structures
The plugin is declared with `LLDB_PLUGIN_DEFINE_ADV(DefaultHighlighter, HighlighterDefault)`. The main method is `DefaultHighlighter::Highlight`, using `HighlightStyle::selected` and `Stream`. Static methods `CreateInstance`, `Initialize`, and `Terminate` integrate with `PluginManager`.

## Control flow
`Highlight` checks whether `cursor_pos` is absent or outside the line. If so, it writes the line unchanged. Otherwise, it writes the substring before the cursor, applies `options.selected` to the single byte at the cursor, and writes the rest. `CreateInstance` always returns a new `DefaultHighlighter` regardless of language. `Initialize` registers the plugin and `Terminate` unregisters it.

## Dependencies
The file depends on `DefaultHighlighter.h`, LLDB highlighter/plugin infrastructure included there, and LLDB stream/style behavior.

## Integration points
This is the fallback highlighter implementation for languages without specialized syntax coloring. It registers with LLDB's plugin manager and conforms to the base `Highlighter` API.

## Risks
Cursor selection is byte-based and styles exactly one byte, so multi-byte characters are not handled as full user-visible characters. The `previous_lines` parameter is intentionally unused. Because `CreateInstance` ignores language, plugin selection logic must prefer more specific highlighters when available.

## Test/build signals
Tests should cover no cursor, cursor at end/out of range, cursor at zero, and cursor in the middle. Build signals are straightforward plugin compilation and successful registration/unregistration.
