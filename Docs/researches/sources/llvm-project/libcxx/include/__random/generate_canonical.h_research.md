# Research: sources/llvm-project/libcxx/include/__random/generate_canonical.h

## Purpose
Implements `std::generate_canonical`, producing a real value in `[0, 1)` with up to the requested number of random bits from a URNG.

## Important APIs/Data Structures
Defines template function `generate_canonical<_RealType, __bits, _URNG>(_URNG&)`. It computes digit count, effective bits, generator range log, number of draws, base, and accumulated sample.

## Control Flow
The function computes how many URNG invocations are needed, accumulates base-`range` digits from `g() - min()`, multiplies the base after each draw, and returns the normalized accumulated value.

## Dependencies
Depends on `__random/log2.h`, `<limits>`, `<cstdint>`, initializer-list compatibility include, and URNG `min`/`max`.

## Integration Points
Used by distributions needing canonical uniform values, including exponential distribution.

## Risks
The computation of range as `max - min + 1` must fit the chosen unsigned type. Bad URNG declarations can break compile-time calculations.

## Test/Build Signals
Tests should cover zero requested bits, small and large URNG ranges, float/double/long double output, C++03 `_Min/_Max` paths, and bounds `[0, 1)`.
