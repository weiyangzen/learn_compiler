# Research: sources/linux/scripts/gcc-plugins/gcc-generate-simple_ipa-pass.h

## Purpose
This header generates boilerplate for a GCC `SIMPLE_IPA_PASS`, providing a small pass class and `make_<PASS_NAME>_pass()` factory.

## Important APIs/data structures
- Required macro: `PASS_NAME`.
- Optional macros: `NO_GATE`, `NO_EXECUTE`, `PROPERTIES_*`, and `TODO_FLAGS_*`.
- Generated class derives from `simple_ipa_opt_pass`.

## Control flow
The header turns `PASS_NAME` into pass-data, class, optional gate/execute wrappers, factory function, and then undefines all temporary macros.

## Dependencies
It depends on GCC pass infrastructure included by `gcc-common.h`.

## Integration points
It is available to Linux GCC plugins needing simple IPA behavior. No listed plugin implementation in this subset includes it directly.

## Risks
As with other pass generators, macro misuse creates compile-time or callback wiring failures. SIMPLE_IPA semantics differ from full IPA passes, so choosing this generator incorrectly can limit available callback behavior.

## Test/build signals
Signals include successful compilation of a plugin using the generator and pass-manager insertion at the chosen reference pass.
