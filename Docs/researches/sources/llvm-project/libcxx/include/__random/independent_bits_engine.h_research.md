# Research: sources/llvm-project/libcxx/include/__random/independent_bits_engine.h

## Purpose
Implements `std::independent_bits_engine`, adapting a base engine to produce unsigned integers with a requested number of independent bits.

## Important APIs/Data Structures
Defines `independent_bits_engine<_Engine, __w, _UIntType>`, helper class `__get_n`, compile-time constants for draw counts, masks, and bit widths, base engine `__e_`, `operator()`, `discard`, `base`, equality, and stream operators.

## Control Flow
`operator()` repeatedly draws from the base engine, rejects values outside computed thresholds, masks accepted bits, shifts the accumulated result, and returns a `w`-bit value. A fallback handles full-range overflow where `_Rp == 0`.

## Dependencies
Depends on seed-sequence filtering, `__random/log2.h`, type traits, move utilities, limits, and stream forward declarations.

## Integration Points
Used by `<random>` adaptors and distributions that need bit-width adaptation from arbitrary engines.

## Risks
Compile-time arithmetic around `_Rp`, masks, and shifts is delicate for engines whose range spans the full working type. Rejection loops can be slow for unfavorable ranges.

## Test/Build Signals
Tests should cover different `w` values, full-width result types, small and large base engine ranges, seed/serialization behavior, and invalid parameter static assertions.
