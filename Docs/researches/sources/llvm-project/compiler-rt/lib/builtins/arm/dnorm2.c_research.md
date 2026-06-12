# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/dnorm2.c

## Purpose
Normalizes denormal double-precision operands for ARM soft-float binary operations.

## Important APIs/Data Structures
Defines `struct dnorm2` and exports `__compiler_rt_dnorm2`. The structure carries raw operands plus extracted exponents, and the function rewrites mantissas with an explicit leading bit plus adjusted exponents.

## Control Flow
The function clears sign/exponent fields, tests each exponent for zero, counts leading zeros for denormal mantissas, shifts the mantissa into normalized position, and updates the exponent to the corresponding out-of-range normalized value. Already-normal inputs receive the explicit hidden bit.

## Dependencies
Includes `stdint.h`. It depends on compiler builtins for leading-zero count and fixed-width integer types.

## Integration Points
Soft-float multiply/divide uncommon paths use this helper after detecting denormal operands but before returning to the normalized arithmetic path.

## Risks
Risks are undefined behavior if the documented nonzero precondition is violated, incorrect leading-zero offsets, and mismatch between the helper's struct layout and assembly callers.

## Test/Build Signals
Build signals are C compilation and ABI layout agreement with assembly. Runtime tests should feed smallest/largest denormals, normal operands, and mixed pairs, then verify mantissa alignment and exponent adjustment.

## Source Notes
This report is based on the listed file only. The file has 60 source lines. Exported or macro-level symbols detected here: `__compiler_rt_dnorm2`. Includes detected here: `stdint.h`.
