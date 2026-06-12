# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/passthru.py

## Purpose
`passthru.py` emits verbatim pass-through content from an XDR specification into generated headers or source files.

## Important APIs/Data Structures
`XdrPassthruGenerator` handles `_XdrPassthru` nodes. The node's `content` string is the payload preserved from parser transformation, with consecutive passthrough lines merged by `xdr_ast`.

## Control Flow
Construction creates a `passthru` template environment. `emit_definition()` renders `definition.j2`; `emit_decoder()` renders `source.j2`. Source subcommands use `emit_decoder()` as the generic source passthrough path.

## Dependencies
It depends on the shared Jinja2 environment and passthrough templates.

## Integration Points
`subcmds.definitions` emits passthrough nodes in headers, and `subcmds.source` emits passthrough nodes amid source generation. This lets protocol specs inject custom C fragments.

## Risks
Pass-through content is emitted verbatim through templates, so malformed or unsafe C text can break generated builds. There is no semantic validation of passthrough content.

## Test/Build Signals
An XDR file containing passthrough lines should reproduce that content in definitions and source output at the original relative position.
