# Research: sources/linux/lib/math/int_pow.c

## Purpose
This file implements integer exponentiation for unsigned 64-bit bases and unsigned exponents. It provides a compact kernel helper for computing `base^exp` without floating point.

## Important APIs/Data Structures
The exported API is `int_pow(u64 base, unsigned int exp)`. It has no persistent data structures; it uses local accumulator and exponentiation-by-squaring state.

## Control Flow
The function initializes the result to 1, then iterates while the exponent is nonzero. If the current exponent bit is set, it multiplies the result by the current base. It squares the base and shifts the exponent right until all bits are consumed.

## Dependencies
It depends on kernel integer types and export support through the included headers in the source. Behavior is plain unsigned arithmetic and therefore wraps on overflow.

## Integration Points
The symbol is exported with `EXPORT_SYMBOL_GPL` and is always built by the math Makefile. The KUnit test in `math/tests/int_pow_kunit.c` exercises common powers and edge cases.

## Risks
Overflow is not checked; results wrap modulo 64 bits. `0^0` follows the implemented accumulator convention and returns 1. Consumers needing saturation or error signaling must not use this helper directly.

## Test/Build Signals
`CONFIG_INT_POW_KUNIT_TEST` builds the KUnit suite. The always-built object should compile in normal kernel library builds.
