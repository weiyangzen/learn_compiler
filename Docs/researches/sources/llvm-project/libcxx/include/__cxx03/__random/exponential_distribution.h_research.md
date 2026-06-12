# Research: sources/llvm-project/libcxx/include/__cxx03/__random/exponential_distribution.h

## Purpose
Implements `std::exponential_distribution`, producing non-negative real values with rate `lambda`.

## Important APIs/Data Structures
`exponential_distribution<RealType>`, nested `param_type`, `lambda()`, `param`, `reset`, `min`, `max`, `operator()`, comparison, and stream operators are provided.

## Control Flow
Generation validates the URNG, draws a canonical uniform real value, and returns `-log(1-u) / lambda` so the result is in `[0, infinity)`. Stream operators serialize or restore the single rate parameter.

## Dependencies
Depends on `generate_canonical`, random real-type and URNG validation, uniform real distribution support, `cmath`, ios forward declarations, and `limits`.

## Integration Points
Exposed through `<random>` and used by `gamma_distribution` for special cases and acceptance-rejection algorithms.

## Risks
Invalid non-positive `lambda` violates preconditions. Uniform values near one can produce very large results, and platform `log` behavior controls edge cases.

## Test/Build Signals
Build signals are valid real result-type instantiation. Test signals include default/custom lambda, min/max, serialization, equality, deterministic generation with a fixed engine, boundary uniform values, and statistical mean smoke tests.
