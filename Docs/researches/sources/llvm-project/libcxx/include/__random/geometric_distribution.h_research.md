# Research: sources/llvm-project/libcxx/include/__random/geometric_distribution.h

## Purpose
Implements `std::geometric_distribution`, generating the number of failures before the first success.

## Important APIs/Data Structures
Defines `geometric_distribution<_IntType>`, nested `param_type` storing probability `__p_`, accessors, `param()`, min/max, equality, and stream operators.

## Control Flow
Generation delegates to `negative_binomial_distribution<result_type>(1, p)`, reusing the negative-binomial implementation for the one-success case. Serialization writes and reads `p`.

## Dependencies
Depends on `negative_binomial_distribution`, `is_valid.h`, `<limits>`, and `iosfwd`.

## Integration Points
Part of public `<random>` and a thin adaptor over negative-binomial logic.

## Risks
Runtime validity of `0 < p <= 1` is trusted. All sampling behavior and overflow risks are inherited from `negative_binomial_distribution`.

## Test/Build Signals
Tests should cover default and custom probability, `p=1`, serialization, valid integer result types, and deterministic output.
