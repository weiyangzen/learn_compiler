# Research: sources/linux/scripts/gcc-plugins/gcc-generate-rtl-pass.h

## Purpose
This header generates boilerplate for a GCC RTL optimization pass, exporting a `make_<PASS_NAME>_pass()` factory for plugin pass registration.

## Important APIs/data structures
- Required macro: `PASS_NAME`.
- Optional macros: `NO_GATE`, `NO_EXECUTE`, `PROPERTIES_*`, and `TODO_FLAGS_*`.
- Generated class derives from `rtl_opt_pass`.

## Control flow
Macro expansion creates pass metadata and a pass class. The generated gate and execute methods call `<pass>_gate()` and `<pass>_execute()` unless suppressed. The header then undefines macro state for reuse.

## Dependencies
It depends on GCC RTL pass classes/types made available through `gcc-common.h`.

## Integration points
`stackleak_plugin.c` uses this generator for its cleanup pass, which runs after RTL expansion when stack frame size is known.

## Risks
RTL pass placement is sensitive: running too early lacks final frame size, while running too late may make instruction deletion unsafe. Callback signatures must match the generated wrappers.

## Test/build signals
Signals include successful plugin compilation and pass-manager registration before the requested RTL reference pass.
