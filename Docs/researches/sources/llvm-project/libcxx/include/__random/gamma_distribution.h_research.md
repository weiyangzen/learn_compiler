# Research: sources/llvm-project/libcxx/include/__random/gamma_distribution.h

## Purpose
Implements `std::gamma_distribution`, generating gamma-distributed real values with shape `alpha` and scale `beta`.

## Important APIs/Data Structures
Defines `gamma_distribution<_RealType>` and nested `param_type` with `__alpha_` and `__beta_`. Provides `alpha()`, `beta()`, `param()`, min/max, equality, and stream operators.

## Control Flow
Generation validates the URNG and branches by shape: `alpha == 1` uses exponential sampling, `alpha > 1` uses an acceptance-rejection method around transformed uniforms, and `alpha < 1` uses a separate acceptance loop involving exponential samples. The result is scaled by `beta`.

## Dependencies
Depends on `exponential_distribution`, `uniform_real_distribution`, `is_valid.h`, `<cmath>`, `<limits>`, and `iosfwd`.

## Integration Points
Used by chi-squared, Fisher-F, negative-binomial, and other distribution implementations.

## Risks
Runtime validation of positive `alpha` and `beta` is not enforced. Acceptance loops can be sensitive to invalid parameters and floating-point edge cases.

## Test/Build Signals
Tests should cover `alpha < 1`, `alpha == 1`, `alpha > 1`, custom beta, stream round trips, deterministic engine output, and dependent distributions.
