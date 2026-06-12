# Research: sources/llvm-project/libcxx/include/__random/binomial_distribution.h

## Purpose
Implements `std::binomial_distribution`, generating the number of successes in `t` Bernoulli trials with success probability `p`.

## Important APIs/Data Structures
Defines `binomial_distribution<_IntType>`, `param_type` with trial count `__t_`, probability `__p_`, modal probability cache `__pr_`, odds ratio `__odds_ratio_`, and mode `__r0_`. It provides `t()`, `p()`, `param()`, min/max, equality, and stream operators.

## Control Flow
Parameter construction precomputes the modal probability using log-gamma when `0 < p < 1`. Generation handles `t=0`, `p=0`, and `p=1` directly, then uses Kemp's modal method by walking probabilities down and up from the mode until a uniform draw is consumed.

## Dependencies
Depends on `__math/gamma.h`, `uniform_real_distribution`, `is_valid.h`, `<cmath>`, and stream forward declarations.

## Integration Points
Part of `<random>` and a model for integer distributions with cached `param_type` state.

## Risks
Precondition enforcement is compile-time only for `IntType`; invalid runtime `t` or `p` values are not checked. Numerical stability depends on `lgamma`, exponentials, and probability recurrence.

## Test/Build Signals
Tests should cover boundary probabilities, `t=0`, small and large trial counts, signed and unsigned valid integer result types, stream round trips, and deterministic sequences for known engines.
