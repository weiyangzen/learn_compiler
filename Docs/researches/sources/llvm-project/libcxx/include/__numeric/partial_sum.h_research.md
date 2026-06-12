# Research: sources/llvm-project/libcxx/include/__numeric/partial_sum.h

## Purpose
Implements `std::partial_sum`, writing each running prefix result to an output range.

## Important APIs/data structures
The header defines the default addition overload and a custom binary operation overload, using input iterator `value_type` as the running state.

## Control flow
For a non-empty range, the first value is copied to output and stored as the running total. Each later element updates the running value with addition or the binary operation and writes the new value.

## Dependencies
It depends on iterator traits and `std::move`.

## Integration points
Included by `<numeric>` for sequential prefix accumulation. C++17 scan algorithms provide related but differently parameterized behavior.

## Risks
The accumulator is value_type, not an arbitrary init type. Move-aware updates in C++20 can affect types with visible moved-from state. Overlapping input/output must follow standard algorithm guarantees.

## Test/build signals
Tests should cover empty and single-element ranges, custom operations, in-place operation, move-aware C++20 behavior, output iterators, and constexpr evaluation.
