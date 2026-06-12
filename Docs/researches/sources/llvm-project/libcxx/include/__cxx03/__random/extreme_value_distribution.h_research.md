# Research: sources/llvm-project/libcxx/include/__cxx03/__random/extreme_value_distribution.h

## Purpose
Implements `std::extreme_value_distribution`, producing real values from a Gumbel-style extreme value distribution.

## Important APIs/Data Structures
`extreme_value_distribution<RealType>`, nested `param_type` storing `a` and `b`, accessors, `param`, `reset`, `min`, `max`, `operator()`, comparison, and stream operators are provided.

## Control Flow
Generation draws a uniform real value and applies the inverse CDF transform `a - b * log(-log(u))` or equivalent. Streaming serializes both parameters with saved stream flags.

## Dependencies
Depends on random real-type validation, uniform real distribution, `cmath`, ios forward declarations, and `limits`.

## Integration Points
Exposed through `<random>` as a standard continuous distribution.

## Risks
Uniform draws at or extremely near zero/one stress nested logarithms and can produce infinities. Invalid non-positive scale `b` violates preconditions and may invert distribution behavior.

## Test/Build Signals
Build signals are valid real result-type instantiation. Test signals include default/custom parameters, min/max infinite bounds, serialization, equality, deterministic fixed-engine output, endpoint-adjacent draws, and statistical location/scale smoke checks.
