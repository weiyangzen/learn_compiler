# Research: sources/linux/tools/net/sunrpc/xdrgen/xdr_parse.py

## Purpose
`xdr_parse.py` centralizes XDR parser construction, global generation flags, and user-friendly parse/transform error reporting for `xdrgen`.

## Important APIs/Data Structures
Global flags `annotate` and `enum_validation` are controlled by setters/getters. `TOKEN_NAMES` maps Lark token names to readable diagnostics. `XdrParseError` aborts parsing after the custom error handler reports context. Public helpers are `make_error_handler()`, `handle_transform_error()`, and `xdr_parser()`.

## Control Flow
Subcommands call `set_xdr_annotate()` and optionally `set_xdr_enum_validation()`, construct a parser with `xdr_parser()`, parse source with `on_error=make_error_handler(...)`, and report semantic transformer failures through `handle_transform_error()`. The parser loads `grammars/xdr.lark` relative to this file using LALR/contextual lexing with strict and position-propagating mode.

## Dependencies
It depends on Python, Lark, and the local grammar file. Error handling assumes Lark exception fields such as line, column, token, expected, and transformer metadata.

## Integration Points
All `subcmds` modules use this file before calling `xdr_ast.transform_parse_tree()`. Generator modules read `get_xdr_annotate()` and `get_xdr_enum_validation()` to influence emitted comments and decoder validation.

## Risks
The global flags are process-wide, so mixed generation operations in one Python process must set them deliberately before each run. Error formatting is coupled to Lark token names, especially anonymous grammar tokens.

## Test/Build Signals
Good input should parse and transform without stderr output. Bad syntax should report `filename:line:column: parse error` with a caret; undefined or invalid semantic constructs should report `semantic error`.
