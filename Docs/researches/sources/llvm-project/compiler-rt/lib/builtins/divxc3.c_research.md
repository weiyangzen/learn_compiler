# Research: sources/llvm-project/compiler-rt/lib/builtins/divxc3.c

## Purpose
Implements complex extended precision division helper `__divxc3` for compiler-generated complex arithmetic.

## Important APIs/Data Structures
Exports `__divxc3` with real and imaginary arguments and returns a complex result. The implementation uses precision-specific floating typedefs from `fp_lib.h` where applicable and math classification helpers from `int_math.h` for finite/NaN/inf handling.

## Control Flow
The routine performs scaled complex division to avoid unnecessary overflow/underflow, choosing the denominator formula based on relative magnitudes of the divisor components. It then repairs NaN results for cases involving infinities or zero divisors according to libgcc-compatible behavior.

## Dependencies
Depends on `fp_lib.h` for normal precisions, `int_lib.h`, and `int_math.h`; the long-double x87 path uses explicit extended helpers instead of the standard precision macro set.

## Integration Points
Used by C/C++ complex division lowering when the target ABI expects `__div?c3` symbols.

## Risks
Complex NaN recovery paths are subtle and easy to regress. Scaling mistakes can overflow intermediate products even when the final mathematical result is representable.

## Test/Build Signals
Build signal is export of `__divxc3`. Tests should cover finite complex pairs, zero components, infinite operands, NaN operands, and very large/small magnitude ratios.
