# Research: sources/llvm-project/libcxx/include/__cxx03/__random/cauchy_distribution.h

## Purpose
Implements `std::cauchy_distribution`, producing real values from a Cauchy distribution with location `a` and scale `b`.

## Important APIs/Data Structures
`cauchy_distribution<RealType>`, nested `param_type`, `a()`, `b()`, `param`, `reset`, `min`, `max`, `operator()`, comparison, and stream operators are provided.

## Control Flow
Generation draws a uniform real value and transforms it with tangent-based inverse CDF logic around the location and scale parameters. Streaming serializes the two parameters with controlled flags.

## Dependencies
Depends on random real-type validation, uniform real distribution, cmath tangent/constants behavior, limits, and ios forward declarations.

## Integration Points
Exposed through `<random>` as one of the standard real-valued distributions.

## Risks
Cauchy tails are heavy, so values near uniform endpoints can overflow or produce infinities. Invalid scale parameters and platform libm tangent behavior affect results.

## Test/Build Signals
Build signals are valid real result-type instantiation. Test signals include default parameters, custom location/scale, serialization round trips, equality, min/max infinite bounds, endpoint-adjacent uniform draws, and statistical median/scale smoke checks.
