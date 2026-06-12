# Research: sources/linux/scripts/kconfig/tests/preprocess/builtin_func/__init__.py

## Purpose
This module tests preprocessor built-in function output and diagnostics.

## Important APIs/Data Structures
It defines one `test(conf)` checking `expected_stdout` and exact `expected_stderr`.

## Control Flow
The test runs `conf.oldaskconfig()`, asserts success, verifies stdout contains expected output, and verifies stderr exactly matches expected warnings.

## Dependencies
It depends on the local preprocessor fixture and expected artifacts.

## Integration Points
It exercises preprocessing through the parser startup path of `conf`.

## Risks
Exact stderr matching is sensitive to file names and line numbers.

## Test/Build Signals
Pass signal is exit 0, stdout contains expected text, and stderr exact match.
