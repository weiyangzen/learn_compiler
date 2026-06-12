# Research: sources/llvm-project/libcxx/include/__random/poisson_distribution.h

## Purpose
Implements `std::poisson_distribution`, producing non-negative integer variates with a configurable mean. The implementation uses a simple multiplicative algorithm for small means and a rejection algorithm using normal and exponential proposals for larger means.

## Important APIs/Data Structures
The template `poisson_distribution<_IntType>` exposes `result_type`, nested `param_type`, constructors, `operator()`, `mean`, `param`, `min`, and `max`. `param_type` stores the mean and precomputed constants `__s_`, `__d_`, `__l_`, `__omega_`, `__c0_` through `__c3_`, and `__c_`.

## Control Flow
`param_type` maps an infinite mean to `numeric_limits<double>::max()` to avoid hangs, then precomputes either the small-mean exponential cutoff or the large-mean rejection constants. Sampling for mean below ten multiplies uniform draws until the product is below `exp(-mean)`. For larger means, it tries a normal proposal, then falls back to exponential-tail rejection until an acceptance inequality succeeds.

## Dependencies
Uses `uniform_real_distribution`, `normal_distribution`, `exponential_distribution`, `__clamp_to_integral`, random type validation, `<cmath>`, `<limits>`, and stream forward declarations.

## Integration Points
This is part of libc++ `<random>` distributions and uses standard `param_type` and stream insertion/extraction conventions. `operator()` accepts any valid URNG and clamps the floating candidate into the requested integer result type.

## Risks
The rejection path is numerically sensitive for very large means and near integer limits; `__clamp_to_integral` is the final safety boundary. Standard preconditions on positive mean are not asserted here. Changes to constants can affect statistical conformance and reproducibility.

## Test/Build Signals
Tests should compile signed and unsigned integer result types, verify default mean and min/max, stream round trips, deterministic sequences for fixed engines, and statistical smoke tests for means below and above ten. Boundary tests should include very large and infinite mean construction.
