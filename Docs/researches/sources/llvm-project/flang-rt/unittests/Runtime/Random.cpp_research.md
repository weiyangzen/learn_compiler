# Research: sources/llvm-project/flang-rt/unittests/Runtime/Random.cpp

## Purpose
This file tests `RANDOM_NUMBER` and `RANDOM_SEED` runtime behavior. It checks approximate uniform distribution properties and seed round-trip reproducibility.

## Important APIs/data structures
The tests use `StaticDescriptor<1>`, `Descriptor::Establish`, `SubscriptValue`, and runtime calls `RTNAME(RandomNumber)`, `RTNAME(RandomSeedSize)`, `RTNAME(RandomSeedGet)`, and `RTNAME(RandomSeedPut)`.

## Control flow
The `Real4` test fills an array of 10,000 floats, computes sample mean and standard deviation, prints diagnostics to stderr, and checks both are within five percent of the uniform distribution expectations. The seed test queries seed size, gets the current seed, generates one value, restores the seed, and expects the next generated value to match.

## Dependencies
Dependencies include `flang/Runtime/random.h`, descriptor/type-code headers, gtest, and `<cmath>`.

## Integration points
The file validates runtime random intrinsic entry points used by lowered Fortran `RANDOM_NUMBER` and `RANDOM_SEED`. It also checks descriptor handling for scalar-like and rank-one integer/real arguments.

## Risks
The statistical test is intentionally loose but still probabilistic. A valid generator could rarely fail by chance, and platform-specific random implementations may differ while still satisfying broad Fortran requirements. The seed-size expectation of one is implementation-specific.

## Test/build signals
Passing tests signal that random harvest descriptors are filled with plausible uniform data and that seed get/put restores deterministic state.
