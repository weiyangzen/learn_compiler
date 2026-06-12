# Research: sources/llvm-project/libcxx/include/__cxx03/__random/fisher_f_distribution.h

## Purpose
Implements `std::fisher_f_distribution`, producing real values from an F distribution with `m` and `n` degrees of freedom.

## Important APIs/Data Structures
`fisher_f_distribution<RealType>`, nested `param_type`, `m()`, `n()`, `param`, `reset`, `min`, `max`, `operator()`, comparison, and stream operators are provided.

## Control Flow
Generation samples two gamma-derived chi-square-like variables using `gamma_distribution`, normalizes them by their degrees of freedom, and returns their ratio.

## Dependencies
Depends on `gamma_distribution`, random real-type validation, ios forward declarations, and `limits`.

## Integration Points
Exposed through `<random>` and layered on gamma sampling to implement the standard F distribution.

## Risks
Very small denominator samples can produce huge or infinite results. Non-positive degrees of freedom are invalid, and numeric behavior inherits gamma distribution edge cases.

## Test/Build Signals
Build signals are valid real result-type instantiation and gamma dependency availability. Test signals include default/custom parameters, serialization, equality, min/max, deterministic fixed-engine output, denominator-near-zero behavior, and statistical mean smoke tests for valid `n > 2`.
