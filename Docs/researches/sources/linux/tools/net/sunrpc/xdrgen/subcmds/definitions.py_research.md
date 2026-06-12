# Research: sources/linux/tools/net/sunrpc/xdrgen/subcmds/definitions.py

## Purpose
`definitions.py` implements the `xdrgen definitions` subcommand, generating C type definitions, constants, passthrough content, RPC procedure numbers, and max-size macros for an XDR specification.

## Important APIs/Data Structures
Functions are `emit_header_definitions()`, `emit_header_maxsize()`, and `subcmd()`. Definition dispatch includes `_XdrConstant`, `_XdrEnum`, `_XdrPointer`, `_RpcProgram`, `_XdrTypedef`, `_XdrStruct`, `_XdrUnion`, and `_XdrPassthru`; max-size dispatch excludes constants and passthrough.

## Control Flow
`subcmd()` sets annotation mode, parses and transforms the input, emits header-top boilerplate for definitions, emits each definition in source order, emits a blank line and max-size macros, emits header-bottom boilerplate, and returns 0. Parser or transformer failures are converted to status 1.

## Dependencies
It depends on `xdr_parse`, `xdr_ast`, and generator modules for constants, enums, pointers, programs, typedefs, structs, unions, passthrough text, and header boilerplate.

## Integration Points
This subcommand produces the definition header side of the generated kernel RPC interface. It shares type metadata with source generation through `xdr_ast` registries such as `max_widths` and `get_header_name()`.

## Risks
Max-size generation assumes symbolic widths are available for referenced types. Unsupported declarations, such as optional-data typedef generation, can raise from the generator even after parsing succeeds.

## Test/Build Signals
`xdrgen definitions sample.x` should produce a compilable C header fragment. Useful checks include constants, enums, public structs, passthrough lines, and RPC programs with excluded APIs.
