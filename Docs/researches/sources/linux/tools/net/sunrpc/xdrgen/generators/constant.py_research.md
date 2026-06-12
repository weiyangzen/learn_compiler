# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/constant.py

## Purpose
`constant.py` generates C definition output for XDR constants.

## Important APIs/Data Structures
The single class `XdrConstantGenerator` extends `SourceGenerator`, stores a Jinja2 environment for `constants`, and handles `_XdrConstant` nodes.

## Control Flow
Construction calls `create_jinja2_environment(language, "constants")`. `emit_definition()` renders `definition.j2` with the constant name and value and prints it. Other emit methods are inherited and unsupported.

## Dependencies
It depends on the shared generator environment and `_XdrConstant` from `xdr_ast`. It also depends on the `templates/C/constants/definition.j2` template for C output.

## Integration Points
`subcmds.definitions.emit_header_definitions()` dispatches `_XdrConstant` nodes to this generator. Constants also feed width calculations in `xdr_ast`.

## Risks
Only definitions are implemented; declarations, source, and max-size methods are not meaningful for constants. Template errors surface at generation time.

## Test/Build Signals
An XDR input containing `const NAME = VALUE;` should make `xdrgen definitions` print the rendered constant definition.
