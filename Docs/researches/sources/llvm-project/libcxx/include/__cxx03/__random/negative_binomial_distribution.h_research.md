# Research: sources/llvm-project/libcxx/include/__cxx03/__random/negative_binomial_distribution.h

## Purpose
Implements `std::negative_binomial_distribution`, returning the number of failures before `k` successes with success probability `p`.

## Important APIs/Data Structures
Defines `negative_binomial_distribution<_IntType>` with `param_type {k, p}`, constructors, `reset`, generation overloads, accessors, min/max, equality, and stream operators.

## Control Flow
For relatively small `k` (`k <= 21*p`) and integer types wider than one byte, generation simulates Bernoulli trials until `k` successes, counting failures. Otherwise it samples a gamma variate with shape `k` and scale `(1-p)/p`, then uses that as the mean for a Poisson distribution. An internal assertion checks for signed overflow in the direct-count path.

## Dependencies
Includes assertion support, Bernoulli, gamma, Poisson, random type validation, `iosfwd`, and `limits`.

## Integration Points
Used directly by `<random>` users and indirectly by `geometric_distribution` with `k == 1`. It composes several other distribution implementations and shares their URNG validation contract.

## Risks
The algorithm switches paths based on parameters and result type size, so statistical behavior and overflow risk concentrate near the threshold. Invalid `p` or `k` parameters are not runtime rejected. The gamma/Poisson path can clamp or overflow through downstream behavior.

## Test/Build Signals
Use deterministic engine vectors for both direct Bernoulli and gamma-Poisson paths, stream round trips, boundary tests for small integer result types, invalid-parameter robustness if libc++ has existing expectations, and assertions for nonnegative failures.
