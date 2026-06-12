# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/program.py

## Purpose
`program.py` generates C procedure-number definitions, argument/result declarations, peer-specific RPC argument/result encoders and decoders, and maximum argument-size macros for XDR RPC programs.

## Important APIs/Data Structures
Helper functions operate per `_RpcVersion` to emit definitions, declarations, argument decoders, result decoders, argument encoders, and result encoders. `XdrProgramGenerator` handles `_RpcProgram` nodes, consults `excluded_apis`, `max_widths`, and `get_header_name()`.

## Control Flow
Program names are normalized by lowercasing and removing `_program` or `_prog`. Definitions iterate versions and procedures, skipping excluded APIs, then emit the program number. Declarations deduplicate argument and result type names. Source generation switches by peer: server decodes arguments and encodes results, while client encodes arguments and decodes results. Max-size selects the widest non-void argument known in `max_widths`.

## Dependencies
It depends on program templates under `templates/C/program`, Jinja2, and AST metadata from `xdr_ast`.

## Integration Points
All non-lint subcommands can dispatch RPC program nodes here. The generated helpers connect type-level XDR encoders/decoders to RPC procedure call surfaces.

## Risks
Procedures whose argument type lacks `max_widths` metadata are skipped for max-argument calculation. Exclusion is name-based, so naming mismatches can leak unwanted APIs.

## Test/Build Signals
An XDR `program` with multiple versions should emit procedure constants, program number, deduplicated declarations, peer-specific source helpers, and `<HEADER>_MAX_ARGS_SZ` when arguments have known widths.
