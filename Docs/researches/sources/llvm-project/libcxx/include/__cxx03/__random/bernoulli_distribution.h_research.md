# Research: sources/llvm-project/libcxx/include/__cxx03/__random/bernoulli_distribution.h

## Purpose
Implements `std::bernoulli_distribution`, producing boolean outcomes with probability `p`.

## Important APIs/Data Structures
`bernoulli_distribution`, nested `param_type`, `p()`, `param`, `reset`, `min`, `max`, `operator()`, equality operators, and stream insertion/extraction operators are provided.

## Control Flow
Generation validates the URNG type, draws a uniform real value in `[0,1)`, and returns whether it is less than the stored probability. Streaming saves/restores stream flags and serializes the probability parameter.

## Dependencies
Depends on random validity checks, uniform real distribution/generate canonical support, ios forward declarations, and stream helpers.

## Integration Points
Exposed through `<random>` and used by clients needing Bernoulli trials or as a building block for higher-level discrete random behavior.

## Risks
Parameter validation is minimal in the header, so probabilities outside `[0,1]` are caller misuse with implementation-defined-looking outcomes. Uniform generation precision affects boundary probabilities near zero and one.

## Test/Build Signals
Build signals are instantiation with valid URNGs. Test signals include `p=0`, `p=1`, mid probabilities, serialization round trips, equality, min/max booleans, and rejection of invalid URNG types.
