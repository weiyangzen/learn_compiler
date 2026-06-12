# Research: sources/linux/lib/math/int_sqrt.c

## Purpose
This file implements integer square-root helpers that return the floor of the square root for unsigned long and 64-bit inputs. It avoids floating point and is safe for kernel use.

## Important APIs/Data Structures
The exported APIs are `int_sqrt(unsigned long x)` and `int_sqrt64(u64 x)`. They use local bit-by-bit state variables rather than external data structures.

## Control Flow
The algorithm chooses the highest relevant even bit position, then walks downward two bits at a time. At each step it forms a candidate partial root, subtracts when the candidate fits, and shifts the accumulated answer. The 64-bit variant follows the same restoring-square-root pattern over a wider input.

## Dependencies
It depends on integer types and export headers. The implementation relies on bit operations and unsigned arithmetic rather than division.

## Integration Points
Both symbols are exported for kernel subsystems needing integer root calculations. `int_sqrt.o` is always built by the math Makefile, and the KUnit test in `math/tests/int_sqrt_kunit.c` validates representative inputs.

## Risks
The helpers return floor values only; callers needing rounding must add their own correction. Boundary values near maximum type width depend on correct starting-bit selection. Since no error is possible for unsigned inputs, misuse is mostly semantic.

## Test/Build Signals
`CONFIG_INT_SQRT_KUNIT_TEST` builds the KUnit tests, including zero, small values, perfect squares, non-perfect squares, and large values.
