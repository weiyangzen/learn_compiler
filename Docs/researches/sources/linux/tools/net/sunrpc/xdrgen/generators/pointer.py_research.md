# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/pointer.py

## Purpose
`pointer.py` generates C structures and encoder/decoder logic for pointer-like XDR structs, represented by `_XdrPointer` nodes when a struct ends with optional self-referential data.

## Important APIs/Data Structures
The module handles `_XdrPointer` and declaration field types including basic, opaque, string, fixed/variable arrays, and optional data. It uses `kernel_c_type()`, `public_apis`, and `get_header_name()` to select C type spelling and macro names.

## Control Flow
Declaration emission is public-API gated. Definition, decoder, and encoder emit an open template, iterate over all fields except the final optional self-reference, emit field-specific templates, and close. Max-size generation renders `<HEADER>_<name>_sz` from the node's symbolic width.

## Dependencies
It depends on shared generator helpers, `xdr_ast` declaration classes, and templates under `templates/C/pointer`.

## Integration Points
The AST transformer creates `_XdrPointer` for recursive optional-data structs. Declaration, definition, source, and max-size subcommand paths dispatch such nodes here.

## Risks
The generator intentionally skips `node.fields[-1]`, so correctness depends on the AST transformer only producing `_XdrPointer` for the expected recursive shape. Unsupported field classes would silently emit nothing for that field.

## Test/Build Signals
A recursive XDR struct with a trailing optional self-reference should generate a finite C struct plus encoder/decoder functions and a max-size macro including `XDR_bool`.
