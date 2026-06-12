# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/generic_128.h

## Purpose
Holds the cached-power tables and large-width arithmetic helpers used by the generic 128-bit Ryu converter.

## Important APIs/Data Structures
- Global constants: `FLOAT_128_POW5_INV_BITCOUNT`, `FLOAT_128_POW5_BITCOUNT`, `POW5_TABLE_SIZE`.
- Cached tables: `GENERIC_POW5_TABLE`, `GENERIC_POW5_SPLIT`, `POW5_ERRORS`, and matching inverse-power tables further in the file.
- Power computation helpers: `generic_computePow5`, `generic_computeInvPow5`.
- Arithmetic helpers: `mul_128_256_shift`, `mulShift`.
- Divisibility and digit helpers: `pow5Factor`, `multipleOfPowerOf5`, `multipleOfPowerOf2`, `decimalLength`, `log10Pow2`, `log10Pow5`.

## Control Flow
Most of the file is data. The executable helpers reconstruct intermediate cached powers from coarse tables plus correction tables, multiply 128-bit inputs by 256-bit cached factors, shift the result back down, and provide the digit-count and logarithm approximations that the generic converter uses for exponent selection.

## Dependencies
- Designed around `uint128_t`.
- Consumed directly by `generic_128.c`.
- Uses compile-time constants instead of runtime allocation or initialization.

## Integration Points
This header is effectively the algorithmic data plane behind `generic_binary_to_decimal`. Its interfaces are tailored to the exact scaling and rounding needs of Ryu’s 128-bit path, not general-purpose big-integer work.

## Risks
- The correction tables (`POW5_ERRORS` and inverse equivalents) are subtle and easy to invalidate during regeneration.
- `decimalLength` and log approximations encode fixed numerical bounds that must track the supported exponent range.
- Large static tables can increase object size and compile memory usage.

## Test/Build Signals
- The file contains explicit assertions on exponent ranges and shift widths, which act as built-in invariants.
- No standalone build hooks exist; validation comes from downstream generic Ryu formatting tests.
