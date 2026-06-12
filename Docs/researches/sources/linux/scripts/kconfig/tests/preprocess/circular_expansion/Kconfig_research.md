# Research: sources/linux/scripts/kconfig/tests/preprocess/circular_expansion/Kconfig

## Purpose
This fixture verifies detection of recursive variable expansion.

## Important APIs/Data Structures
It defines `X = $(Y)`, `Y = $(X)`, then expands `$(X)` through `$(info ...)`.

## Control Flow
Recursive variable expansion enters `X`, then `Y`, then `X` again. The preprocessor recursion guard should report an error and abort.

## Dependencies
It depends on recursive variable flavor handling and `exp_count` recursion detection.

## Integration Points
The paired Python test expects `oldaskconfig` failure and matching stderr.

## Risks
If recursion detection only catches direct self-reference, this two-variable cycle would loop until depth limit or memory exhaustion.

## Test/Build Signals
Pass signal is nonzero exit with exact expected stderr.
