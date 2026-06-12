# Research: sources/linux/scripts/gcc-plugins/gcc-generate-gimple-pass.h

## Purpose
This header generates boilerplate for a GCC GIMPLE optimization pass. Plugin code defines `PASS_NAME` and optional callback/property macros, includes this file, and receives a `make_<PASS_NAME>_pass()` factory.

## Important APIs/data structures
- Required macro: `PASS_NAME`.
- Optional macros: `NO_GATE`, `NO_EXECUTE`, `PROPERTIES_*`, and `TODO_FLAGS_*`.
- Generated `pass_data`, class derived from `gimple_opt_pass`, and `make_*_pass()` factory.

## Control flow
Preprocessor concatenation builds names from `PASS_NAME`. The generated pass calls `<pass>_gate()` and `<pass>_execute()` unless disabled, supports cloning, then undefines all user and internal macros.

## Dependencies
It depends on GCC pass classes/types from `gcc-common.h` and an in-scope `g` context pointer.

## Integration points
`latent_entropy_plugin.c`, `randomize_layout_plugin.c`, and `stackleak_plugin.c` include this header to register GIMPLE passes with `PLUGIN_PASS_MANAGER_SETUP`.

## Risks
Misdefining or forgetting `PASS_NAME` fails preprocessing. Callback signatures must match the generated wrappers, and the macro cleanup means definitions are intentionally one-shot per include.

## Test/build signals
Signals include successful plugin compilation and a registered pass whose name matches the macro string.
