# Research: sources/llvm-project/libcxx/include/__random/bernoulli_distribution.h

## Purpose
Implements `std::bernoulli_distribution`, producing Boolean outcomes with probability `p` for `true`.

## Important APIs/Data Structures
Defines `bernoulli_distribution`, nested `param_type` storing `double __p_`, `result_type = bool`, `p()`, `param()`, `min()`, `max()`, equality operators, and stream insertion/extraction.

## Control Flow
Generation validates the URNG type at compile time, constructs a `uniform_real_distribution<double>`, draws a value, and returns whether it is less than `p`. Stream operators save/restore formatting flags and serialize only `p`.

## Dependencies
Depends on `__random/is_valid.h`, `uniform_real_distribution`, `iosfwd`, and stream flag-save helpers available through surrounding random infrastructure.

## Integration Points
Used by higher-level distributions such as `negative_binomial_distribution` and by the public `<random>` header.

## Risks
The constructor does not enforce `0 <= p <= 1`; standard preconditions are trusted. Out-of-range probabilities produce degenerate or nonsensical behavior.

## Test/Build Signals
Tests should cover default probability, `p=0`, `p=1`, serialization round trips, invalid URNG rejection, and equality of parameter objects.
