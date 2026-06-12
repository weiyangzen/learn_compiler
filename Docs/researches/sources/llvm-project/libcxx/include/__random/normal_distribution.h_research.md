# Research: sources/llvm-project/libcxx/include/__random/normal_distribution.h

## Purpose
Implements `std::normal_distribution`, generating normally distributed real values using a polar Box-Muller transform with one cached spare value.

## Important APIs/Data Structures
Defines `normal_distribution<_RealType>`, nested `param_type` with mean and standard deviation, cached value `__v_`, cache flag `__v_hot_`, property accessors, `reset`, `param`, min/max, equality, and stream operators.

## Control Flow
If a cached spare value is available, generation consumes it. Otherwise it repeatedly samples two uniform values in `[-1, 1]` until they fall inside the unit circle, computes the Box-Muller factor, caches one transformed value, and returns the other scaled by stddev and shifted by mean.

## Dependencies
Depends on `uniform_real_distribution`, `is_valid.h`, `<cmath>`, `<limits>`, and `iosfwd`.

## Integration Points
Used directly by public `<random>` and by `lognormal_distribution`, which delegates state and serialization to it.

## Risks
Runtime validity of positive stddev is trusted. Serialization includes cache state, so compatibility depends on preserving the stream format. Equality compares cache state as well as parameters.

## Test/Build Signals
Tests should cover cache use and reset, serialization with and without hot cache, default/custom parameters, deterministic output, and invalid real type rejection.
