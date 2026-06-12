# Research: sources/linux/tools/net/sunrpc/xdrgen/xdr_ast.py

## Purpose
`xdr_ast.py` defines the abstract syntax tree and transformer for the XDR language accepted by `xdrgen`. It also tracks type metadata needed for C code generation, such as symbolic widths, max widths, public APIs, big-endian types, excluded procedures, and pass-by-reference structs.

## Important APIs/Data Structures
Global registries include `big_endian`, `excluded_apis`, `header_name`, `public_apis`, `structs`, `pass_by_reference`, `constants`, `symbolic_widths`, and `max_widths`. Dataclasses model declarations, constants, enums, structs, pointer-like recursive structs, typedefs, unions, RPC procedures/versions/programs, passthrough text, `Definition`, and `Specification`. `ParseToAst` converts Lark parse-tree productions into these nodes.

## Control Flow
During transformation, built-in and defined types are converted to `_XdrTypeSpecifier` subclasses, declarations compute widths in `__post_init__`, structs ending in optional self-reference become `_XdrPointer`, pragmas update global generation lists, and passthrough definitions are merged when consecutive. `transform_parse_tree()` runs the generated Lark transformer and applies passthrough merging.

## Dependencies
It depends on Python dataclasses, Lark `ast_utils`, `Transformer`, and parse metadata. Width calculation depends on constants being defined before dependent declarations and on `max_widths`/`symbolic_widths` being populated as the specification is transformed.

## Integration Points
Subcommands call `transform_parse_tree()` and dispatch on the resulting node classes. Generator modules import the node classes and global registries to decide templates, public declaration emission, header names, endian handling, and max-size macros.

## Risks
Several registries are module globals and are not reset between parses in a long-lived process. Forward references can raise `KeyError` during transform if widths are not known yet. Optional-data typedefs are parsed but some generators still raise `NotImplementedError`.

## Test/Build Signals
`xdrgen lint` is the end-to-end AST validation signal. Unit-level checks should parse constants, typedefs, structs, unions, programs, pragmas, and passthrough blocks, then verify registry updates and max-size metadata.
