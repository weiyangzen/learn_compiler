# Research: sources/llvm-project/libcxx/include/__cxx03/__random/chi_squared_distribution.h

## Purpose
Implements `std::chi_squared_distribution`, producing real values with `n` degrees of freedom.

## Important APIs/Data Structures
`chi_squared_distribution<RealType>`, nested `param_type` storing `n`, accessors, `param`, `reset`, `min`, `max`, `operator()`, comparison, and stream operators are provided.

## Control Flow
Generation delegates to a `gamma_distribution` parameterized as a chi-squared distribution, typically shape `n/2` and scale `2`, then returns the sampled value.

## Dependencies
Depends on `gamma_distribution`, random real-type validation, limits, and ios forward declarations.

## Integration Points
Exposed through `<random>` and layered on the gamma distribution implementation to avoid duplicating continuous-distribution sampling code.

## Risks
Correctness inherits gamma distribution numeric risks, especially for very small or very large degrees of freedom. Invalid non-positive `n` violates distribution preconditions.

## Test/Build Signals
Build signals are valid real result-type instantiation and gamma distribution availability. Test signals include default `n`, custom degrees of freedom, serialization, equality, min/max, boundary-small `n`, and statistical mean/variance smoke tests.
