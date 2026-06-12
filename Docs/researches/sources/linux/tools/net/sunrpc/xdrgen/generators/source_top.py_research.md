# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/source_top.py

## Purpose
`source_top.py` emits the top boilerplate for generated C source files, using peer-specific templates.

## Important APIs/Data Structures
`XdrSourceTopGenerator` extends `Boilerplate`, uses `find_xdr_program_name(root)` for the program name, and passes input filename plus mtime to the selected peer template.

## Control Flow
Construction creates a `source_top` template environment. `emit_source()` derives the program name, selects `<peer>.j2`, renders it with program, filename, and modification time, and prints the result.

## Dependencies
It depends on `os.path.getmtime()`, `time.ctime()`, shared generator helpers, `Specification`, and source-top templates for `server` and `client`.

## Integration Points
`subcmds.source.generate_server_source()` and `generate_client_source()` call this before emitting encoders and decoders.

## Risks
Generated output changes with input mtime, which can affect reproducibility. If no program exists and no header pragma is set, the program name falls back to `noprog`.

## Test/Build Signals
Server and client source generation should start with different peer templates and include a normalized program name from either pragma or RPC program definition.
