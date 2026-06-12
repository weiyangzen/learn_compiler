# Research: sources/llvm-project/libcxx/include/__random/uniform_int_distribution.h

## Purpose
Implements `std::uniform_int_distribution`, producing unbiased integers in a closed interval `[a, b]`.

## Important APIs/Data Structures
The header defines helper `__independent_bits_engine<_Engine, _UIntType>` and the public `uniform_int_distribution<_IntType>`. `param_type` stores bounds `__a_` and `__b_`; distribution API includes constructors, `operator()`, `a`, `b`, `param`, min/max, equality, and stream operators.

## Control Flow
`operator()` computes the unsigned range width. A width of one returns `a`; a full unsigned width samples all bits. Otherwise it computes the number of bits needed, uses `__independent_bits_engine` to assemble unbiased bits from the URNG with rejection, and rejects values outside the desired range.

## Dependencies
Uses bit counting, random validity checks, compile-time log2, unsigned type traits, `<cstdint>`, `<limits>`, and stream declarations. The helper depends on URNG `min` and `max`.

## Integration Points
Used broadly by `<random>` and by other distributions requiring integer selection. `__independent_bits_engine` is an internal reusable primitive for unbiased bit extraction.

## Risks
Unsigned wraparound is intentional and UBSan is disabled for the core operator. Bounds are not visibly checked for `a <= b`; violating preconditions can alter range width. Correctness depends on avoiding modulo bias and handling engines whose result range spans the full working type.

## Test/Build Signals
Tests should cover signed and unsigned result types, tiny and full-width ranges, non-zero lower bounds, engines with unusual min/max, stream round trips, and distribution uniformity smoke tests.
