# Research: sources/llvm-project/libcxx/include/__cxx03/__random/student_t_distribution.h

## Purpose
Implements `std::student_t_distribution`, generating Student t variates with configurable degrees of freedom.

## Important APIs/Data Structures
Defines `student_t_distribution<_RealType>` with nested `param_type {n}`, constructors, `reset`, generation overloads, accessor `n`, `param`, min/max, equality, and stream operators. It stores a `normal_distribution` for the numerator.

## Control Flow
Generation constructs a gamma distribution with shape `n/2` and scale `2`, samples it for the chi-square denominator, samples the cached normal distribution for the numerator, and returns `normal * sqrt(n / gamma_sample)`. Reset clears the embedded normal cache.

## Dependencies
Includes `gamma_distribution.h`, `normal_distribution.h`, real-type validation, `cmath`, `iosfwd`, and `limits`.

## Integration Points
Composes existing random distributions under the standard distribution API. It depends on normal distribution cached state but equality only compares parameters in this header.

## Risks
The gamma distribution is constructed per call, so parameter validity and performance are tied to repeated construction. Degrees of freedom are not runtime-validated; nonpositive values can produce invalid gamma parameters or arithmetic. Equality ignores embedded normal cached state, unlike `normal_distribution` itself.

## Test/Build Signals
Deterministic generation for fixed engines, reset behavior, parameter streaming, min/max infinities, real-type instantiation, and edge cases for degrees of freedom near zero or very large values are the important signals.
