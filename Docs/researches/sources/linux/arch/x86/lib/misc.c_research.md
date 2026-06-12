# Research: sources/linux/arch/x86/lib/misc.c

## Purpose
Provides a small helper for counting how many decimal digits are needed to print an integer, including the sign.

## Important APIs/Data Structures
- Defines `num_digits(int val)`.
- Uses a `long long` threshold variable `m` to avoid overflow while growing powers of ten.

## Control Flow
- Starts with one digit, increments once more for negatives, normalizes the value, then multiplies the threshold by ten until the value fits below it.

## Dependencies
- Includes `asm/misc.h`.

## Integration Points
- Simple utility available to x86-specific formatting or setup code that needs digit counts without pulling in larger helpers.

## Risks
- Negating `INT_MIN` in signed arithmetic is traditionally delicate, though the widening threshold mitigates only the counting loop, not the negation itself.
- Very small utility, but caller assumptions about exact formatting width still depend on this logic.

## Test/Build Signals
- Plain C helper with no exports; validation is indirect through callers.
