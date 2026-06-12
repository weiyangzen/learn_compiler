# Research: sources/linux/scripts/kconfig/tests/preprocess/variable/Kconfig

## Purpose
This fixture tests Kconfig preprocessor variables and user-defined functions.

## Important APIs/Data Structures
It defines simple variables with `:=`, recursive variables with `=`, append assignments with `+=`, variable references on the left-hand side, and function-style variable `greeting` using positional arguments `$(1)` and `$(2)`.

## Control Flow
Warnings emit observed expansion results after mutations to `X` and `Y`. Simple variables should preserve assignment-time values; recursive variables should reflect use-time values; append inherits flavor for defined variables and defaults to recursive for undefined variables.

## Dependencies
It depends on `variable_add()`, recursive/simple expansion semantics, append handling, argument substitution, and function invocation parsing.

## Integration Points
The paired Python test checks exact stderr output from warning calls.

## Risks
Changing expansion timing or append spacing would alter expected output and potentially many Kconfig files.

## Test/Build Signals
Pass signal is successful parse and exact expected stderr.
