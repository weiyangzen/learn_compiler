# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Rust/tree-sitter-rust/scanner.c

## Purpose
This file implements the Rust grammar's external scanner for Tree-sitter. It handles lexical cases that are hard or impossible to express cleanly in the grammar DSL, especially string contents, raw string delimiters, float literals, and doc/block comments.

## Important APIs/data structures
The scanner implements Tree-sitter external scanner entry points: create, destroy, serialize, deserialize, and `tree_sitter_rust_external_scanner_scan`. `enum TokenType` must match the grammar's `externals` order. `Scanner` stores `opening_hash_count` for raw strings. `BlockCommentProcessing` tracks nested block-comment state and depth.

## Control flow
The scan function first rejects error-recovery mode via `ERROR_SENTINEL`. It prioritizes block comment/doc marker handling when those tokens are valid, then normal string content, line doc content, whitespace skipping, raw string start/content/end, and finally float literals. Raw string start counts hashes after an optional `b` or `c` prefix and `r`; content scans until a closing quote with the same hash count; end consumes the matching delimiter. Float parsing distinguishes integer member access such as `1.max(2)` from real float forms. Block comment scanning supports nested comments and treats unterminated comments as successful content for highlighting purposes.

## Dependencies
The scanner depends on Tree-sitter C headers `tree_sitter/parser.h` and `tree_sitter/alloc.h`, plus wide-character helpers from `<wctype.h>`. Its token ordering must remain synchronized with `grammar.js`.

## Integration points
The CMake grammar helper compiles this scanner alongside generated `parser.c` into the `tree-sitter-rust` library. The generated Rust parser calls this scanner whenever an external token is valid.

## Risks
Serialized scanner state stores the raw string hash count in one byte, so extremely large hash counts can overflow. External token ordering mismatches between grammar and scanner would silently corrupt parsing. Unterminated block comments are deliberately accepted for highlighting, which differs from strict compiler parsing. Byte-wise character handling around Unicode is limited mostly to wide digit/alpha checks.

## Test/build signals
Tests should cover normal strings, escapes, byte/C raw strings, raw strings with varying hash counts, raw interpolation-like sequences, float suffixes and exponent forms, integer method access, line doc comments, outer/inner block doc comments, nested block comments, empty comments, and unterminated comments for highlighter behavior.
