# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/__init__.py

## Purpose
This module defines shared generator infrastructure for `xdrgen`: Jinja2 environment creation, template lookup, program/header naming helpers, XDR-to-kernel C type mapping, and abstract base classes for boilerplate and source generators.

## Important APIs/Data Structures
Key functions are `create_jinja2_environment()`, `get_jinja2_template()`, `find_xdr_program_name()`, `header_guard_infix()`, and `kernel_c_type()`. Base classes `Boilerplate` and `SourceGenerator` define the emit method surface expected by subcommands.

## Control Flow
Generator classes call `create_jinja2_environment("C", xdr_type)` to load templates from `templates/C/<xdr_type>`, install globals such as `annotate`, `public_apis`, `pass_by_reference`, and `structs`, then render specific templates. Unsupported languages raise `NotImplementedError`.

## Dependencies
It depends on `pathlib`, Jinja2, `xdr_ast` metadata, and `xdr_parse.get_xdr_annotate()`. It assumes the template directory layout exists relative to the `xdrgen` package.

## Integration Points
Every type-specific generator imports this module. Subcommands rely on the common abstract method names (`emit_declaration`, `emit_definition`, `emit_decoder`, `emit_encoder`, `emit_maxsize`, `emit_source`) for dispatch.

## Risks
Only language `"C"` is implemented. The base classes raise `NotImplementedError` rather than using `abc`, so missing overrides are caught at runtime. Template globals are snapshots of module state when environments are created.

## Test/Build Signals
Generator smoke tests should instantiate each concrete generator with `language="C"` and verify template lookup succeeds. Unsupported languages should raise `NotImplementedError`.
