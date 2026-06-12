# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/header_top.py

## Purpose
`header_top.py` emits opening boilerplate for generated declaration and definition headers, including header guards and source-file metadata.

## Important APIs/Data Structures
`XdrHeaderTopGenerator` extends `Boilerplate`, uses `header_guard_infix(filename)` for guard names, and passes `filename` plus `mtime` to templates.

## Control Flow
Construction creates a `header_top` template environment. `emit_declaration()` renders `declaration/header.j2`; `emit_definition()` renders `definition/header.j2`; both include the input file modification time. `emit_source()` is a no-op.

## Dependencies
It depends on `os.path.getmtime()`, `time.ctime()`, shared generator helpers, and header-top Jinja2 templates.

## Integration Points
Declarations and definitions subcommands call this before emitting AST-specific content. It must match `header_bottom.py` for balanced guards.

## Risks
Generated output changes when the input file mtime changes, which can affect reproducible builds. Missing input files or inaccessible mtimes fail generation before templates render.

## Test/Build Signals
Generated headers should start with the expected guard and metadata comments. Re-running after touching the source file should update the rendered mtime.
