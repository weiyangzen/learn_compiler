# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/struct.py

## Purpose
`struct.py` generates C definitions, public declarations, encoder/decoder functions, and max-size macros for ordinary XDR structs.

## Important APIs/Data Structures
The module handles `_XdrStruct` and field declarations such as basic, string, fixed/variable opaque, fixed/variable arrays, and optional data. It uses `kernel_c_type()`, `public_apis`, `get_header_name()`, and field templates keyed by each declaration's `template` value.

## Control Flow
Declaration output is gated by public API pragmas. Definition, decoder, and encoder paths render an open template, emit each field with a type-specific template, then render close. Max-size output joins `node.symbolic_width()` into `<HEADER>_<struct>_sz`.

## Dependencies
It depends on shared generator helpers, AST declaration classes, and `templates/C/struct`.

## Integration Points
Subcommands dispatch `_XdrStruct` nodes here for headers and source. Struct names are also tracked in `xdr_ast.structs` and `pass_by_reference` for other generator decisions.

## Risks
Unsupported field node types are silently ignored by the helper chain. Optional data in ordinary structs has templates, but recursive optional self-reference is expected to become `_XdrPointer` instead.

## Test/Build Signals
A struct covering each supported field type should generate C member declarations, decoder statements, encoder statements, and a max-size macro that matches the sum of field symbolic widths.
