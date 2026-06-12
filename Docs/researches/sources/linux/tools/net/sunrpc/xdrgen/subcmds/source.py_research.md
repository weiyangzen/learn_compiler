# Research: sources/linux/tools/net/sunrpc/xdrgen/subcmds/source.py

## Purpose
`source.py` implements the `xdrgen source` subcommand, generating C encoder and decoder function bodies for server-side or client-side RPC peers.

## Important APIs/Data Structures
Important functions are `emit_source_decoder()`, `emit_source_encoder()`, `generate_server_source()`, `generate_client_source()`, and `subcmd()`. Dispatch covers enums, pointers, typedefs, structs, unions, and RPC programs; passthrough nodes are emitted by `XdrPassthruGenerator`.

## Control Flow
`subcmd()` sets annotation and enum-validation flags, parses and transforms the input, then dispatches by `args.peer`. Server source emits source-top boilerplate, then decoders/passthrough, then encoders. Client source emits source-top boilerplate, then encoders/passthrough, then decoders.

## Dependencies
It depends on `xdr_parse`, `xdr_ast`, `XdrSourceTopGenerator`, type-specific generators, and passthrough generation. The `--no-enum-validation` option affects enum decoder templates through the shared parser flag.

## Integration Points
The top-level executable routes `source` here. Generated source is paired with headers from the `definitions` and `declarations` subcommands.

## Risks
Client source has a TODO noting missing PROC macros. Dispatch silently skips unsupported node types such as constants in source output, which is expected but important for users to understand.

## Test/Build Signals
`xdrgen source --peer server sample.x` and `xdrgen source --peer client sample.x` should emit source with the expected encoder/decoder ordering. Enum validation toggling should alter decoder output when enum templates use the flag.
