# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Swift/tree-sitter-swift/scanner.c

## Purpose
This file implements the Swift Tree-sitter external scanner. It handles nested multiline comments, raw string state, implicit semicolon/newline decisions, custom operators, compiler directives, and special token suppression needed by the Swift grammar.

## Important APIs/data structures
The scanner implements Tree-sitter external scanner entry points: create, destroy, reset, serialize, deserialize, and `tree_sitter_swift_external_scanner_scan`. `enum TokenType` must match the grammar's external token order. Operator metadata is stored in `OPERATORS`, `OP_ILLEGAL_TERMINATORS`, `OP_SYMBOLS`, `OP_SYMBOL_SUPPRESSOR`, and `RESERVED_OPS`. `ScannerState` stores `ongoing_raw_str_hash_count`. `ParseDirective` communicates whether helper parsing found a token, consumed a slash, hit EOF, or should continue.

## Control flow
The main scan function first consumes whitespace and decides whether to emit explicit or implicit semicolons. It then parses multiline comments before operator handling so comment openers are not misclassified as custom operators. Next it scans recognized operators or custom operators, with special handling for cross-semi tokens and `try!` suppression. If no earlier token is emitted, it scans raw string parts, interpolation boundaries, and endings while preserving hash-count state.

Helper flow includes `eat_operators`, which tracks possible fixed operators, reserved operators, and legal custom operators until a match is found; `eat_comment`, which supports nested `/* ... */`; `eat_whitespace`, which promotes newlines or semicolons to semicolon tokens while suppressing semicolons before continuation operators; `find_possible_compiler_directive`, which maps hash-prefixed directive names; and `eat_raw_str_part`, which handles raw string starts, content, interpolation, and ends.

## Dependencies
The scanner depends on `tree_sitter/parser.h`, C allocation/free functions, `<string.h>`, and `<wctype.h>`. It relies on exact token-order synchronization with `grammar.js`.

## Integration points
The CMake grammar helper compiles this scanner with generated `parser.c` into `tree-sitter-swift`. The Swift grammar invokes it whenever external tokens are valid, and LLDB indirectly uses it through the generated parser returned by `SwiftTreeSitterHighlighter`.

## Risks
Token count and enum order are brittle contracts with the grammar. The create function calls `calloc(0, sizeof(struct ScannerState))`, which is unusual because the first argument is zero and can return a zero-sized allocation instead of a state-sized allocation on standard C libraries. Semicolon inference and custom-operator scanning are complex and may mis-handle edge cases. Raw string scanning consumes hash characters even on some failed paths, so ordering at the end of the scan function is important.

## Test/build signals
Tests should cover nested multiline comments, EOF in comments, explicit semicolons, newline semicolon suppression before operators/keywords, custom operators and reserved operators, `try!`, hash directives, raw strings with multiple hash counts, raw string interpolation, and scanner state serialization/deserialization.
