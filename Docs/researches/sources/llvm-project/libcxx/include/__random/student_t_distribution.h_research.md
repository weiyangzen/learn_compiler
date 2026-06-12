# Research: sources/llvm-project/libcxx/include/__random/student_t_distribution.h

## Purpose
Implements `std::student_t_distribution`, generating Student's t variates with parameter `n` degrees of freedom.

## Important APIs/Data Structures
The template exposes `result_type`, nested `param_type` storing `__n_`, constructors, `reset`, `operator()`, `n`, `param`, `min`, `max`, equality, and stream operators. The distribution keeps a `normal_distribution<result_type> __nd_` as reusable state.

## Control Flow
Sampling constructs a `gamma_distribution` with shape `n / 2` and scale `2`, draws a gamma variate, draws a normal variate from the cached normal distribution, and returns `normal * sqrt(n / gamma)`. `reset` resets the cached normal distribution.

## Dependencies
Uses `gamma_distribution`, `normal_distribution`, random validation, `<cmath>`, `<limits>`, and stream declarations.

## Integration Points
Part of `<random>` distribution set. It composes existing distribution implementations, so changes in gamma or normal distribution affect this distribution's output.

## Risks
The header does not validate positive `n`; invalid values can lead to gamma-domain issues or NaNs. Reconstructing `gamma_distribution` on each call is simple but may be a performance hotspot. Serialization stores only `n`, not cached normal state, matching visible implementation behavior.

## Test/Build Signals
Tests should cover default `n`, parameter access, reset, stream round trip, deterministic output under fixed engines, and statistical smoke tests for representative degrees of freedom. Negative or zero `n` should be treated as precondition tests if libc++ has debug-mode coverage.
