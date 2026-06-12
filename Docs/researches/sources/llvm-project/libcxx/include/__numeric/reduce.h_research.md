# Research: sources/llvm-project/libcxx/include/__numeric/reduce.h

## Purpose
Implements sequential C++17 `std::reduce` overloads.

## Important APIs/data structures
The file defines `reduce(first, last, init, binary_op)`, `reduce(first, last, init)` defaulting to `std::plus<>`, and `reduce(first, last)` defaulting the initial value to value-initialized iterator value_type.

## Control flow
The implementation loops from first to last and updates `init` by invoking the binary operation with `std::move(init)` and the current element.

## Dependencies
It depends on default arithmetic operations, iterator traits, and `std::move`.

## Integration points
Included by `<numeric>`, with execution-policy overloads supplied by `pstl.h`.

## Risks
The sequential implementation is left-to-right even though the standard permits less strict ordering for reduce; user operations should still be associative for portability with policy overloads. Moving the accumulator is observable for custom types.

## Test/build signals
Tests should cover empty ranges, default initial value, custom binary operation, move-sensitive accumulators, constexpr C++20 evaluation, and C++17 availability.
