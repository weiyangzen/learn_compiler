# Research: sources/llvm-project/libcxx/include/__cxx03/__random/binomial_distribution.h

## Purpose
Implements `std::binomial_distribution`, producing counts of successes over `t` Bernoulli trials with probability `p`.

## Important APIs/Data Structures
`binomial_distribution<IntType>`, nested `param_type` storing `t` and `p`, accessors, `param`, `reset`, `min`, `max`, `operator()`, comparison, and stream operators are the main APIs.

## Control Flow
The distribution precomputes parameter-derived constants in `param_type::__init`. Generation chooses an algorithm based on the parameters, using uniform real draws and transformed rejection/inversion style logic to return an integer count in `[0,t]`.

## Dependencies
Depends on random validity checks, uniform real distribution, math functions, limits, ios forward declarations, and stream state helpers.

## Integration Points
Exposed through `<random>` for discrete count sampling and used by user code that needs standard-compatible binomial distribution behavior.

## Risks
The algorithm has many numeric boundary cases: very small/large `p`, large `t`, symmetry around `p > 0.5`, and integer clamping. Parameter values outside standard preconditions can create poor loops or invalid math.

## Test/Build Signals
Build signals are valid integer result-type instantiation. Test signals include `t=0`, `p=0`, `p=1`, small and large trial counts, symmetry cases, serialization, equality, min/max, and statistical smoke tests.
