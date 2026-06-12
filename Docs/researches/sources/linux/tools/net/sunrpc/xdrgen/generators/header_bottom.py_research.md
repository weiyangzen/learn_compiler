# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/header_bottom.py

## Purpose
`header_bottom.py` emits the closing boilerplate for generated declaration and definition headers.

## Important APIs/Data Structures
`XdrHeaderBottomGenerator` extends `Boilerplate` and uses `header_guard_infix(filename)` plus header-bottom templates.

## Control Flow
Construction creates a `header_bottom` environment. `emit_declaration()` renders `declaration/header.j2`; `emit_definition()` renders `definition/header.j2`; `emit_source()` is a no-op.

## Dependencies
It depends on the shared generator helpers and header-bottom Jinja2 templates. The imported `os.path` and `time` are unused in this file.

## Integration Points
The declarations and definitions subcommands call this after all generated body content. It pairs with `XdrHeaderTopGenerator`.

## Risks
If header guard infix calculation changes, top and bottom generators must remain consistent. Source generation intentionally does not use this boilerplate.

## Test/Build Signals
Generated headers should end with the expected guard-closing template using the same infix as the header top.
