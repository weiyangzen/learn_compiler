# Research: sources/llvm-project/libc/config/linux/power/config.json

## Purpose
Overrides Linux Power string configuration.

## Important APIs/data structures
The JSON sets `LIBC_CONF_STRING_LENGTH_IMPL` to `element` under the `string` section.

## Control flow
Configuration tooling consumes the static JSON value; no runtime control flow exists.

## Dependencies
Depends on the config system recognizing the option and the element string-length implementation being available.

## Integration points
Applies to Power Linux target builds and may override the generic Linux vector string-length default.

## Risks
Only length implementation is overridden; first-character search falls back to generic behavior if inherited by config processing. Element implementation may trade performance for portability.

## Test/build signals
Power Linux string tests and generated config output should confirm the element length implementation.
