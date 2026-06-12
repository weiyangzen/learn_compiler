# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/TreeSitterHighlighter.cpp

## Purpose
This file implements LLDB's generic Tree-sitter highlighter engine. Language-specific subclasses provide a Tree-sitter language and highlight query; this class parses source text, executes the query, maps captures to LLDB styles, and writes highlighted output with cursor styling.

## Important APIs/data structures
The key methods are `TSState::~TSState`, `TSState::operator bool`, `GetTSState`, `GetStyleForCapture`, `HighlightRange`, and `Highlight`. `TSState` owns `TSParser *parser` and `TSQuery *query`. `HLRange` stores byte start/end and style. The implementation uses Tree-sitter APIs including `ts_parser_new`, `ts_parser_set_language`, `ts_query_new`, `ts_parser_parse_string`, `ts_query_cursor_new`, `ts_query_cursor_exec`, and `ts_query_cursor_next_capture`.

## Control flow
`GetTSState` lazily creates a parser, sets the subclass language, compiles the subclass highlight query, logs failures, and caches the result. `Highlight` falls back to unformatted output if state creation or parsing fails. Otherwise it parses `previous_lines + line`, executes the query on the root node, collects styled capture ranges, sorts by start byte and then shorter match length, skips overlapping ranges, and emits unhighlighted or highlighted ranges in order. `HighlightRange` applies a style to a byte range and, if the cursor falls inside that range and has not yet been highlighted, nests the selected style around the cursor byte.

## Dependencies
The file depends on `TreeSitterHighlighter.h`, LLDB logging and stream utilities, LLVM `StringRef`, `StringSwitch`, and scope-exit utilities, C++ vectors/sorting through included headers, and the Tree-sitter C API.

## Integration points
Rust and Swift highlighter subclasses inherit this implementation and provide `GetLanguage` and `GetHighlightQuery`. The capture-name mapping translates common Tree-sitter highlight query names into LLDB's `HighlightStyle` fields, integrating query output with LLDB terminal styling.

## Risks
The code parses `previous_lines + line` but uses capture byte offsets directly against `line`, so captures from previous lines can be outside the current line and skipped by range bounds; however offsets for current-line tokens are shifted by `previous_lines.size()`, which can prevent highlighting when previous context is non-empty unless callers provide line-local text or the query offsets are otherwise adjusted. The parsed `TSTree *tree` is not deleted in this function, which appears to leak per highlight call. Cursor highlighting is byte-based. Overlapping captures are resolved by sorting and skipping, so broad captures can suppress later nested captures depending on order.

## Test/build signals
Tests should cover parser/query creation failures, empty and invalid queries, capture mapping, overlapping captures, cursor selection inside styled and unstyled ranges, non-ASCII text, and calls with non-empty `previous_lines`. Build validation requires Tree-sitter headers/libraries and successful linkage with language grammar targets.
