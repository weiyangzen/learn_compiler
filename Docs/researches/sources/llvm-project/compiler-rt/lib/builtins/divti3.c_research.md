# Research: sources/llvm-project/compiler-rt/lib/builtins/divti3.c

## Purpose
Implements signed 128-bit integer division helper `__divti3`.

## Important APIs/Data Structures
Defines `fixint_t`, `fixuint_t`, and `COMPUTE_UDIV` before including `int_div_impl.inc`, producing the precision-specific signed division routine.

## Control Flow
The shared implementation records the quotient sign, converts operands to unsigned magnitudes, performs unsigned division, and reapplies the sign to the quotient. ARM EABI aliases are present where applicable in the 32-bit path.

## Dependencies
Depends on `int_lib.h` and `int_div_impl.inc` through this wrapper.

## Integration Points
Used by generated code for signed division on targets lacking inline support or needing libgcc ABI symbols.

## Risks
Divide-by-zero and signed overflow are not made safe here; the helper implements the compiler runtime primitive. Macro definitions must match the intended width.

## Test/Build Signals
Build should produce `__divti3` and any conditional ABI aliases. Runtime tests need sign combinations, one, minus one, powers of two, and minimum signed numerator cases.
