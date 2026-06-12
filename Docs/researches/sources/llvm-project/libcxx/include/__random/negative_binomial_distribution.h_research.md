# Research: sources/llvm-project/libcxx/include/__random/negative_binomial_distribution.h

## Purpose
Implements `std::negative_binomial_distribution`, generating the number of failures before `k` successes with success probability `p`.

## Important APIs/Data Structures
Defines `negative_binomial_distribution<_IntType>`, nested `param_type` with `__k_` and `__p_`, accessors, `param()`, min/max, equality, and stream operators.

## Control Flow
For small enough `k` relative to `p` and result type size, generation simulates Bernoulli trials until `k` successes, counting failures. Otherwise it samples a gamma variate and feeds it to `poisson_distribution`, using the gamma-Poisson mixture representation.

## Dependencies
Depends on `bernoulli_distribution`, `gamma_distribution`, `poisson_distribution`, `is_valid.h`, assertions, `<limits>`, and `iosfwd`.

## Integration Points
Used by `geometric_distribution` for the `k=1` case and exposed through public `<random>`.

## Risks
The direct Bernoulli path includes an internal assertion guarding against signed overflow of the failure count. Runtime validity of `k` and `p` is trusted.

## Test/Build Signals
Tests should cover direct and gamma-Poisson paths, tiny integer result types, `k=0`, `p=1`, stream round trips, and deterministic fixed-engine output.
