# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_cfcmpeq_check_nan.c

## Purpose
Provides the C NaN predicate used by `__aeabi_cfcmpeq`.

## Important APIs/Data Structures
Uses integer representations of single-precision values via `int_lib.h` types.

## Control Flow
Tests the input float bit patterns for exponent-all-ones with nonzero fraction and returns whether either operand is NaN.

## Dependencies
Includes `../int_lib.h` and `<stdint.h>`.

## Integration Points
Called from ARM assembly before dispatching to normal flag comparison.

## Risks
Must agree with assembly calling convention for argument registers and boolean result.

## Test/Build Signals
Cover quiet NaN, signaling NaN, infinities, zeros, and ordinary finite inputs.
