# Research: sources/linux/scripts/kconfig/tests/preprocess/builtin_func/Kconfig

## Purpose
This fixture verifies Kconfig preprocessor built-in functions.

## Important APIs/Data Structures
It uses `$(info,...)`, `$(warning-if,...)`, `$(error-if,...)`, user-defined shorthand `warning`, `$(shell,...)`, `$(filename)`, and `$(lineno)`.

## Control Flow
Parsing expands each function in order. `error-if,n,...` should be a no-op, `info` prints stdout, warning functions print stderr with file/line context, shell output is normalized by removing trailing newlines and converting embedded newlines to spaces.

## Dependencies
It depends on `preprocess.c` built-in function dispatch and shell execution.

## Integration Points
The paired Python test checks stdout and stderr against expected artifacts.

## Risks
Line-number-sensitive output can change if fixture spacing changes. Shell behavior depends on standard `echo` and `printf` availability.

## Test/Build Signals
Pass signal is successful parse plus expected stdout/stderr.
