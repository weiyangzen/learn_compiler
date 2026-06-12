# Research: sources/linux/scripts/kconfig/tests/err_transitional/Kconfig

## Purpose
This fixture verifies invalid transitional symbol definitions are rejected.

## Important APIs/Data Structures
It defines several `BAD_*` symbols with `transitional` plus illegal properties: default, prompt, select, imply, depends, range, and missing type. `OTHER_SYMBOL` supports select/imply/depends cases.

## Control Flow
The parser accepts the syntax, then `transitional_check_sanity()` should reject transitional symbols with properties or dependency/visibility conditions beyond allowed help text and type.

## Dependencies
It depends on parser support for the `transitional` property and post-parse sanity checks.

## Integration Points
The paired test runs `olddefconfig()` and expects failure.

## Risks
Adding new legal transitional behavior would require updating this fixture and expected stderr.

## Test/Build Signals
Pass signal is exit code 1 and expected transitional-symbol error output.
