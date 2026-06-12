# Research: sources/llvm-project/libcxx/include/__numeric/adjacent_difference.h

## Purpose
Implements `std::adjacent_difference`, producing the first element followed by differences or custom binary operation results between adjacent input values.

## Important APIs/data structures
The file defines the default subtraction overload and a custom binary operation overload. It uses `iterator_traits<InputIterator>::value_type` to hold the previous value.

## Control flow
For non-empty ranges, it copies the first element to output, then loops over remaining inputs. Each iteration copies the current value, writes `current - previous` or `op(current, previous)`, and updates the previous value by moving from the current copy.

## Dependencies
It depends on iterator traits and `std::move`.

## Integration points
Included by `<numeric>` and used for prefix-difference transformations, with output iterator compatibility.

## Risks
The algorithm stores values by value, so expensive or non-copyable value types can be problematic depending on standard requirements. Input and output overlap semantics must match the standard expectations.

## Test/build signals
Tests should cover empty and single-element ranges, custom binary operations, overlapping input/output, move-aware C++20 behavior, input/output iterator categories, and constexpr mode.
