# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/typedef.py

## Purpose
`typedef.py` generates C definitions, public declarations, encoder/decoder functions, and max-size macros for XDR typedef declarations.

## Important APIs/Data Structures
It dispatches on `_XdrDeclaration` subclasses inside `_XdrTypedef`: basic, string, fixed/variable opaque, fixed/variable array, optional data, and void. Helper functions emit declaration, definition, decoder, encoder, and max-size output for the contained declaration.

## Control Flow
`XdrTypedefGenerator` creates a `typedef` template environment and delegates each public emit method to helper functions. Public declarations are gated by `public_apis`. Optional-data typedefs raise `NotImplementedError`; void typedef usage raises `ValueError`.

## Dependencies
It depends on Jinja2, shared generator helpers, `kernel_c_type()`, `get_header_name()`, and AST declaration classes.

## Integration Points
Declarations, definitions, source, and max-size subcommands dispatch `_XdrTypedef` nodes here. Typedef metadata is also recorded by `xdr_ast` for width and pass-by-reference decisions.

## Risks
Optional-data typedef support is incomplete even though the parser can create `_XdrOptionalData`. Declaration output requires public API pragmas, which can surprise users expecting every typedef to be declared.

## Test/Build Signals
Typedefs for built-ins, strings, opaque data, and arrays should generate definitions/source/max-size output. Tests should assert optional-data typedefs fail clearly.
