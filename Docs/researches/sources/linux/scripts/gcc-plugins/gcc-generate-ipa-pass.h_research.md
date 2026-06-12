# Research: sources/linux/scripts/gcc-plugins/gcc-generate-ipa-pass.h

## Purpose
This header generates boilerplate for a GCC IPA pass. It supports summary, optimization-summary, statement-fixup, function-transform, variable-transform, gate, and execute callbacks.

## Important APIs/data structures
- Required macro: `PASS_NAME`.
- Optional `NO_*` macros suppress individual IPA callbacks.
- `FUNCTION_TRANSFORM_TODO_FLAGS_START`, `PROPERTIES_*`, and `TODO_FLAGS_*` tune pass metadata.
- Generated class derives from `ipa_opt_pass_d`.

## Control flow
The preprocessor maps `PASS_NAME` to generated callback names, creates `pass_data`, constructs an `ipa_opt_pass_d`, optionally emits gate/execute methods, exports `make_<PASS_NAME>_pass()`, then undefines all temporary macros.

## Dependencies
It depends on GCC IPA pass types and helper macros from `gcc-common.h`.

## Integration points
Although no listed plugin implementation includes this header in this subset, it is part of the shared Linux GCC plugin framework for IPA-capable plugins.

## Risks
IPA pass constructor signatures are particularly GCC-version-sensitive. The callback macro set is large, so accidental omission can wire a null callback where behavior was expected.

## Test/build signals
Signals would include compiling an IPA plugin using this generator and seeing its pass inserted at the requested pass-manager point.
