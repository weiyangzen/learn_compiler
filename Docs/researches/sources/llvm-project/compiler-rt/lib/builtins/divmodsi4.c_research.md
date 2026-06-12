# Research: sources/llvm-project/compiler-rt/lib/builtins/divmodsi4.c

## Purpose
Implements signed 64-bit division-with-remainder helper `__divmodsi4` for compiler-generated calls that need both results.

## Important APIs/Data Structures
Exports the libgcc-compatible `__divmodsi4` symbol. It writes the remainder through an out-parameter and returns the quotient, using compiler-rt integer typedefs from `int_lib.h`.

## Control Flow
The function derives sign masks for both operands, converts `a` and `b` to unsigned magnitudes, calls `__udivmodsi4` to compute the unsigned quotient and remainder, reapplies the quotient sign, stores the remainder with the dividend sign, and returns the signed quotient.

## Dependencies
Depends on `int_lib.h` and the sibling unsigned helper `__udivmodsi4`.

## Integration Points
Used when optimizers lower paired quotient/remainder operations to one runtime call.

## Risks
Signed overflow and divide-by-zero are not separately guarded; behavior follows the low-level compiler runtime contract. The out-parameter must be valid.

## Test/Build Signals
Build signal is export of `__divmodsi4`. Runtime tests should compare quotient and stored remainder for positive/negative operands, exact division, nonzero remainder, and minimum signed values.
