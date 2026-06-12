# Research: sources/llvm-project/libcxx/include/__numeric/transform_exclusive_scan.h

## Purpose
Implements C++17 `std::transform_exclusive_scan`, combining unary transformation with exclusive prefix scanning.

## Important APIs/data structures
The single overload accepts input range, output iterator, initial value, binary operation, and unary operation.

## Control flow
For each element, the algorithm saves the current exclusive value, updates the running state with `binary(init, unary(*first))`, writes the saved value, then advances.

## Dependencies
It depends only on configuration macros and standard-mode gating.

## Integration points
Included by `<numeric>` with other scan algorithms.

## Risks
The output range must be large enough. The order of unary and binary operation calls is sequential and observable. Moving is not used here, so expensive accumulator copies may matter.

## Test/build signals
Tests should cover empty ranges, custom unary and binary operations, output iterator behavior, side-effect ordering, constexpr C++20 evaluation, and C++17 availability.
