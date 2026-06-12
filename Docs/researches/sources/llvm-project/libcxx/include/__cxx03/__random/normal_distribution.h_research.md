# Research: sources/llvm-project/libcxx/include/__cxx03/__random/normal_distribution.h

## Purpose
Implements `std::normal_distribution` using the polar Box-Muller transform and a one-value cache.

## Important APIs/Data Structures
Defines `normal_distribution<_RealType>` with nested `param_type {mean, stddev}`, constructors, `reset`, generating overloads, accessors, min/max, equality, and stream operators. Private state includes `__v_` and `__v_hot_` for the cached second normal variate.

## Control Flow
When a cached value is hot, generation returns it and clears the flag. Otherwise it draws uniform real values in `[-1, 1]` until they fall inside the unit circle and are nonzero, computes `sqrt(-2*log(s)/s)`, caches one transformed coordinate, and returns the other scaled by standard deviation and shifted by mean.

## Dependencies
Includes real-type validation, `uniform_real_distribution.h`, `cmath`, `iosfwd`, and `limits`.

## Integration Points
Serves as a building block for lognormal, Poisson large-mean proposal generation, and Student-t distributions. Its stream format includes parameters, cache flag, and optional cached value so downstream distributions that embed it can preserve state.

## Risks
The cached state affects equality and reproducibility; forgetting to reset it changes generated sequences. The rejection loop assumes a valid URNG and a functioning uniform real distribution. Stream format changes would affect lognormal serialization too.

## Test/Build Signals
Known deterministic sequences, cache/equality behavior, `reset`, param overload not replacing stored params, stream round trip with and without cached values, and support for all valid real types are the main signals.
