# Research: sources/llvm-project/libcxx/include/__cxx03/__random/poisson_distribution.h

## Purpose
Implements `std::poisson_distribution`, producing nonnegative integer counts with a configurable mean.

## Important APIs/Data Structures
Defines `poisson_distribution<_IntType>` with nested `param_type` storing mean and precomputed constants for small-mean or large-mean algorithms. Provides constructors, `reset`, generation overloads, `mean`, `param`, min/max, equality, and stream operators.

## Control Flow
The parameter constructor clamps infinite means to the largest finite double to avoid hangs, then precomputes either `exp(-mean)` for small means or normal/exponential rejection constants for large means. Generation uses product-of-uniforms inversion when mean is below 10. For larger means it first tries a normal proposal and squeeze tests, then falls back to exponential proposal rejection using approximations for Poisson probabilities. Results are clamped to the integer result type.

## Dependencies
Includes `clamp_to_integral`, exponential, normal, uniform real distributions, random validation, `cmath`, `iosfwd`, and `limits`.

## Integration Points
Used directly and by `negative_binomial_distribution` gamma-Poisson sampling. It composes several distributions and is a high-complexity statistical implementation in the random subsystem.

## Risks
The rejection algorithm is numerically delicate and has many constants; small edits can bias results or introduce nontermination. Mean infinity handling is intentional. Integral clamping can hide overflow for very large means but is necessary for result type bounds.

## Test/Build Signals
Use known deterministic vectors for small and large means, boundary mean around 10, infinite mean handling, stream round trip, min/max, and result clamping for narrow integer types. Statistical tests should be separate from conformance sequence tests.
