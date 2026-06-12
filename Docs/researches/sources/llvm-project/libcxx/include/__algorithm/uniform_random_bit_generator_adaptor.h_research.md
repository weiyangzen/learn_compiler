# Research: sources/llvm-project/libcxx/include/__algorithm/uniform_random_bit_generator_adaptor.h

## Purpose
Adapts legacy or non-URBG random function objects to the uniform random bit generator interface expected by shuffle-like algorithms.

## Important APIs/Data Structures
Defines an adaptor class with `result_type`, `min`, `max`, constructor from a generator reference, and `operator()` that returns generated bits in the required unsigned range.

## Control Flow
The adaptor stores a reference to the supplied generator and exposes URBG-compatible static bounds. Each call invokes the underlying generator with an appropriate bound or conversion, then returns the value as `result_type` for use by distributions or shuffle internals.

## Dependencies
Depends on integer type traits, limits or numeric bounds, libc++ config, and utility references/forwarding.

## Integration Points
Used by `shuffle.h` or deprecated `random_shuffle` compatibility code to bridge older random callbacks into modern distribution-based selection.

## Risks
Bias can be introduced if bounds or conversions are wrong. Lifetime of the referenced generator must outlive the adaptor. Signed/unsigned conversions need careful handling for large difference types.

## Test/Build Signals
Tests should use deterministic legacy generators, verify `min`/`max` shape, compile with shuffle/random_shuffle modes, and exercise large bounds.
