# Research: sources/llvm-project/libcxx/include/__cxx03/__random/gamma_distribution.h

## Purpose
Implements `std::gamma_distribution`, producing positive real values parameterized by shape `alpha` and scale `beta`.

## Important APIs/Data Structures
`gamma_distribution<RealType>`, nested `param_type`, `alpha()`, `beta()`, `param`, `reset`, `min`, `max`, `operator()`, comparison, and stream operators are provided.

## Control Flow
Generation validates the URNG and branches on shape. `alpha == 1` delegates to exponential sampling. `alpha > 1` uses an acceptance-rejection algorithm with uniform draws, square roots, and logarithms. `alpha < 1` uses an exponential/uniform rejection method. The accepted variate is multiplied by `beta`.

## Dependencies
Depends on `exponential_distribution`, random real-type and URNG validation, uniform real distribution, `cmath`, ios forward declarations, and `limits`.

## Integration Points
Exposed through `<random>` and used by chi-squared and Fisher-F distributions as a lower-level continuous sampler.

## Risks
Acceptance loops depend on valid positive parameters and high-quality uniform draws. Edge cases around `alpha` near zero or one, overflow in `pow`/`log`, and invalid `beta` can cause poor behavior or invalid results.

## Test/Build Signals
Build signals are valid real result-type instantiation. Test signals include all three shape branches, default/custom parameters, serialization, equality, min/max, deterministic fixed-engine output, small/large alpha and beta, and statistical mean/variance smoke tests.
