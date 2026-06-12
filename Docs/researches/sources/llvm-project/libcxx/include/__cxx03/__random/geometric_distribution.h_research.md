# Research: sources/llvm-project/libcxx/include/__cxx03/__random/geometric_distribution.h

## Purpose
Implements `std::geometric_distribution` for C++03 libc++, producing the number of failures before the first success for a Bernoulli process parameterized by success probability `p`.

## Important APIs/Data Structures
Defines `geometric_distribution<_IntType>` with `result_type`, nested `param_type`, constructors from `double` or `param_type`, `reset`, `operator()(URNG&)`, `operator()(URNG&, param_type)`, accessors `p`, `param`, `min`, `max`, equality operators, and stream insertion/extraction operators.

## Control Flow
The distribution stores only `param_type __p_`. Generation delegates directly to `negative_binomial_distribution<result_type>(1, p)`, so the actual sampling path is the negative-binomial implementation with `k == 1`. Streaming writes and reads the single probability value using decimal, fixed/scientific formatting preservation helpers.

## Dependencies
Includes `is_valid.h` for the integer type static assertion, `negative_binomial_distribution.h` for sampling, `iosfwd`, and `limits` for range bounds.

## Integration Points
The class is part of the random distribution family and shares the common libc++ distribution shape: stateless `reset`, immutable `param_type` comparisons, and iostream serialization used for engine/distribution state persistence.

## Risks
No runtime validation enforces `0 < p <= 1`; invalid probabilities are passed into the delegated negative-binomial path. Any behavioral or numeric issue in `negative_binomial_distribution` is inherited. Serialization compatibility depends on keeping the single-field text format stable.

## Test/Build Signals
Compile tests should instantiate supported signed and unsigned integer result types and reject unsupported ones. Runtime tests should cover deterministic sequences for known engines, `param` round trips, `min()==0`, `max()==numeric_limits<Int>::max()`, and stream round-tripping.
