# Research: sources/llvm-project/libcxx/include/__numeric/transform_reduce.h

## Purpose
Implements sequential C++17 `std::transform_reduce` overloads.

## Important APIs/data structures
The header defines unary-transform reduce, binary two-range transform reduce with custom operations, and two-range default overload using `std::plus<>` and `std::multiplies<>`.

## Control flow
Unary form transforms each input element and folds it into `init`. Binary form advances two input ranges together, transforms paired values, and folds the result into `init`. The accumulator is moved into the reduction operation on each step.

## Dependencies
It depends on default arithmetic operations, move utilities, and configuration macros.

## Integration points
Included by `<numeric>`, with execution-policy overloads supplied by PSTL when enabled.

## Risks
The second range must be long enough for two-range overloads. Sequential order here may differ from policy overload ordering. Move-aware accumulation can affect custom types.

## Test/build signals
Tests should cover unary and binary forms, default operations, custom operations, empty ranges, move-sensitive accumulators, constexpr C++20 evaluation, and C++17 availability.
