# Research: sources/llvm-project/libcxx/include/__random/exponential_distribution.h

## Purpose
Implements `std::exponential_distribution`, transforming canonical uniform samples into exponential random values with rate `lambda`.

## Important APIs/Data Structures
Defines `exponential_distribution<_RealType>`, nested `param_type` with `__lambda_`, accessors, `param()`, min/max, equality, and stream operators.

## Control Flow
Generation validates the URNG type and returns `-log(1 - generate_canonical(...)) / lambda`. Stream operators serialize and restore `lambda`.

## Dependencies
Depends on `generate_canonical`, `uniform_real_distribution`, `is_valid.h`, `<cmath>`, `<limits>`, and `iosfwd`.

## Integration Points
Used directly by `<random>` and internally by `gamma_distribution`.

## Risks
Runtime validity of `lambda > 0` is not enforced. Values near one from `generate_canonical` can produce large outputs.

## Test/Build Signals
Tests should cover default and custom lambda, serialization, fixed-engine reproducibility, and valid real type enforcement.
