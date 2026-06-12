# Research: sources/linux/include/linux/reciprocal_div.h

## Purpose
This header provides precomputed reciprocal division helpers for replacing repeated division by a mostly invariant 32-bit divisor with multiplication, shifts, and adjustment operations.

## Important APIs/Data Structures
`struct reciprocal_value` contains multiplier `m` and shift fields `sh1` and `sh2` for the basic algorithm. `reciprocal_value()` computes that structure, and `reciprocal_divide()` performs the fast division. `struct reciprocal_value_adv` contains multiplier `m`, shift `sh`, exponent `exp`, and `is_wide_m` for advanced JIT-oriented division. `reciprocal_value_adv()` computes the advanced form.

## Control Flow
Callers compute reciprocal metadata on the slow path when the divisor is known, then call `reciprocal_divide(a, R)` repeatedly for changing dividends. The advanced variant is intended for code generation: callers handle large-divisor exceptions, optional pre-shifts, power-of-two cases, and then emit either wide-multiplier or normal multiply/shift sequences.

## Dependencies
The header depends on fixed-width integer types and boolean support from `linux/types.h`. It relies on implementation code for reciprocal metadata generation.

## Integration Points
It integrates with performance-sensitive code that divides many values by the same divisor, and with JIT compilers that want cheaper generated divide sequences.

## Risks
The optimization is valid only for unsigned 32-bit division and only when the reciprocal structure was computed for the same divisor. The advanced form has an explicit exception for divisors requiring unavailable host `u128` division and must be used exactly as documented.

## Test/Build Signals
Useful tests compare reciprocal results against normal division across divisor and dividend ranges, including powers of two, large divisors, and advanced wide-multiplier cases. Build signals are consumers compiling on 32-bit and 64-bit architectures.
