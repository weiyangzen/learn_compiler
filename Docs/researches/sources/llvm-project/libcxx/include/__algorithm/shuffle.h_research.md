# Research: sources/llvm-project/libcxx/include/__algorithm/shuffle.h

## Purpose
Implements `std::shuffle` and legacy `random_shuffle` support where enabled, randomly permuting a random-access range.

## Important APIs/Data Structures
Key APIs include `shuffle`, internal uniform random bit generator adaptation, and possible `random_shuffle` overloads depending on standard mode. Data structures include random-access iterators, iterator difference types, `uniform_int_distribution`, and generator references/adaptors.

## Control Flow
The shuffle loop walks the range and, for each position after the first, draws a uniform index in the processed prefix and swaps the current element with that position. Legacy random shuffle uses either a default random source or caller-supplied random function in older standard modes.

## Dependencies
Depends on iterator operations, iterator traits, uniform distributions, URBG adaptor support, swap/iter_swap helpers, and standard-version configuration.

## Integration Points
Connects `<algorithm>` with `<random>`. It depends on the URBG concept and libc++ iterator operations for swapping, and it may expose removed/deprecated APIs depending on `_LIBCPP_STD_VER`.

## Risks
Uniformity depends on unbiased bounded integer generation. Off-by-one distribution bounds break Fisher-Yates behavior. Legacy overload availability must match standard mode and ABI expectations.

## Test/Build Signals
Tests should use deterministic engines to verify swap traces, cover empty/single-element ranges, custom URBGs, deprecated availability, and large difference types.
