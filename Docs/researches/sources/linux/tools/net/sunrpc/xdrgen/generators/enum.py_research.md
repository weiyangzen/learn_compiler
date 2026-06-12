# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/enum.py

## Purpose
`enum.py` generates C definitions, public declarations, encoder/decoder functions, and max-size macros for XDR enum types.

## Important APIs/Data Structures
`XdrEnumGenerator` handles `_XdrEnum` nodes. It consults `public_apis` to decide declaration emission, `big_endian` for endian-specific templates, `get_header_name()` for macro names, and `get_xdr_enum_validation()` for decoder validation behavior.

## Control Flow
Definitions render open, one enumerator per node enumerator, and close templates. Decoders and encoders choose normal or big-endian templates. Max-size output renders a macro named `<HEADER>_<enum>_sz` with width `XDR_int`.

## Dependencies
It depends on shared Jinja2 environments under `templates/C/enum`, `xdr_ast` metadata, and the parser-level enum validation flag.

## Integration Points
Declarations, definitions, and source subcommands all dispatch enum nodes here. The generated macros also contribute to RPC argument-size calculations through header consumers.

## Risks
Public declarations only appear when an XDR pragma added the enum name to `public_apis`. Big-endian behavior depends on exact type-name matches in `big_endian`.

## Test/Build Signals
Sample enums should generate C enum definitions, encoder/decoder functions, and a max-size macro; adding a big-endian pragma should switch to `_be` templates.
