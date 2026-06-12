# Research: sources/linux/tools/net/sunrpc/xdrgen/subcmds/declarations.py

## Purpose
`declarations.py` implements the `xdrgen declarations` subcommand, generating function declaration headers for XDR types and RPC program procedure argument/result helpers.

## Important APIs/Data Structures
The main functions are `emit_header_declarations(root, language, peer)` and `subcmd(args)`. Dispatch maps AST node classes `_XdrEnum`, `_XdrPointer`, `_XdrTypedef`, `_XdrStruct`, `_XdrUnion`, and `_RpcProgram` to their corresponding generator classes.

## Control Flow
`subcmd()` sets annotation mode, parses the input file, transforms it to an AST, emits top header boilerplate, emits declarations for supported definitions in source order, emits bottom header boilerplate, and returns 0. Parse or transform failures return 1 after formatted diagnostics.

## Dependencies
It depends on Lark exceptions, `xdr_parse`, `xdr_ast`, and generator modules for header boilerplate and type-specific declarations. It uses the same C/Jinja2 template environment as the rest of the generator stack.

## Integration Points
The top-level `xdrgen` executable routes the `declarations` subcommand here. Generated output is intended to be paired with definitions and source output for kernel RPC code.

## Risks
Constants and passthrough nodes are intentionally skipped in declarations. Public declaration emission also depends on `public_apis` pragmas inside the AST/global registry, so missing pragmas can produce less output than expected.

## Test/Build Signals
`xdrgen declarations sample.x` should print a header guard and declaration templates. Invalid XDR should return status 1 with parse or semantic diagnostics.
