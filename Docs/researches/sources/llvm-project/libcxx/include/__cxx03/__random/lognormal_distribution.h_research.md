# Research: sources/llvm-project/libcxx/include/__cxx03/__random/lognormal_distribution.h

## Purpose
Implements `std::lognormal_distribution` by exponentiating samples from an embedded normal distribution.

## Important APIs/Data Structures
Defines `lognormal_distribution<_RealType>` with nested `param_type {m, s}`, constructors, `reset`, generating overloads, accessors `m`, `s`, `param`, min/max, equality, and stream operators that delegate to the embedded `normal_distribution`.

## Control Flow
The class stores `normal_distribution<result_type> __nd_`. Generation calls `__nd_` with either current or temporary normal parameters and returns `std::exp` of the normal sample. Reset forwards to the normal distribution to clear cached Box-Muller state.

## Dependencies
Includes real-type validation, `normal_distribution.h`, `cmath`, `iosfwd`, and `limits`.

## Integration Points
Composes with the normal distribution implementation and inherits its cached-state semantics and serialization format. It is part of the standard distribution family under `<random>`.

## Risks
Because streaming delegates to `normal_distribution`, serialized lognormal state includes the normal cache, not just `m` and `s`. Large normal samples can overflow the exponential result; parameter validity is not runtime-checked.

## Test/Build Signals
Tests should cover parameter access, reset clearing cached normal state, deterministic sampling with fixed engines, min/max bounds, equality including embedded normal state, and stream round-trip compatibility.
