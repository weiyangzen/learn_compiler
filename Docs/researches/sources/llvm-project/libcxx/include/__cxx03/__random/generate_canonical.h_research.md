# Research: sources/llvm-project/libcxx/include/__cxx03/__random/generate_canonical.h

## Purpose
Provides the C++03 libc++ implementation of `std::generate_canonical`, converting repeated URNG outputs into a floating-point value with a requested number of random bits in the half-open interval `[0, 1)`. It is a small algorithm header used by real-valued distributions and user code that needs canonical normalized variates.

## Important APIs/Data Structures
The only exported API is `template <class _RealType, size_t __bits, class _URNG> _RealType generate_canonical(_URNG&)`. It computes `__dt` from `numeric_limits<_RealType>::digits`, limits the requested precision with `__b = min(__bits, __dt)`, derives the URNG range `__rp`, chooses the number of draws `__k` using `__log2`, and accumulates a scaled radix expansion in `_RealType`.

## Control Flow
The function initializes an accumulator and multiplier, then loops `__k` times. Each iteration subtracts `URNG::min()` from the engine output, multiplies by the current radix weight, adds to the accumulator, and multiplies the weight by the engine range. The final value is divided by the accumulated radix weight so the result is normalized.

## Dependencies
Includes `__random/log2.h`, `cstdint`, and `limits`; depends on the URNG static `min()`/`max()` contract and on `numeric_limits` traits for both the real type and the engine result type.

## Integration Points
This header is an internal implementation unit for `<random>` and is consumed by distribution code or by the umbrella random header. It relies on libc++ namespace and visibility macros from `__config`, but does not own engine state or serialization.

## Risks
Precision and overflow behavior depend on the computed radix range `_URNG::max() - _URNG::min() + 1`, so unusual URNG result types can stress the arithmetic. The algorithm assumes a valid uniform random number generator but does not perform the stronger `__libcpp_random_is_valid_urng` static check present in distribution headers.

## Test/Build Signals
Build signals are template instantiation across float/double/long double and URNGs with narrow, 32-bit, 64-bit, and full-range outputs. Runtime tests should assert the result is always less than 1, nonnegative, deterministic for fixed engines, and close to expected standard sequences.
