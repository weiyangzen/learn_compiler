# Research: sources/llvm-project/libcxx/include/__cxx03/__random/uniform_real_distribution.h

## Purpose
Implements `std::uniform_real_distribution`, mapping canonical random real values to a half-open interval `[a, b)`.

## Important APIs/Data Structures
Defines `uniform_real_distribution<_RealType>` with `param_type {a, b}`, constructors, `reset`, generation overloads, accessors, min/max, equality, and stream operators.

## Control Flow
Generation calls `std::generate_canonical<result_type, numeric_limits<result_type>::digits>(g)`, multiplies by `b-a`, and adds `a`. The param overload uses supplied bounds without modifying stored parameters. Streaming serializes the two bounds.

## Dependencies
Includes `generate_canonical.h`, real-type validation, `iosfwd`, and `limits`.

## Integration Points
Used directly and by many other distributions, including normal, Poisson, piecewise constant, and piecewise linear. It is the common source of uniform real samples in this header slice.

## Risks
Correct half-open behavior depends on `generate_canonical` never returning 1. Invalid or reversed bounds are not runtime checked here. Floating overflow or precision loss can occur for extreme `a`/`b` values.

## Test/Build Signals
Tests should cover all valid real types, deterministic fixed-engine outputs, `a == b` or narrow intervals according to libc++ expectations, min/max accessors, stream round trips, and integration in dependent distributions.
