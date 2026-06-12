# Research: sources/llvm-project/libcxx/include/__cxx03/__numeric/accumulate.h

## Purpose
Implements `std::accumulate` for C++03 libc++.

## Important APIs/Data Structures
`accumulate(InputIterator first, InputIterator last, T init)` and the binary-operation overload are the only APIs.

## Control Flow
The algorithm walks `[first,last)`, updating `init` by `init + *it` or `binary_op(init, *it)` on each iteration, then returns the final value.

## Dependencies
Depends on `__config` and move support where the implementation conditionally moves the accumulator in newer language modes.

## Integration Points
Exposed through `<numeric>` and used as a fundamental left-fold algorithm over input ranges.

## Risks
It is order-sensitive and uses the accumulator type `T`, so narrow or non-associative arithmetic can overflow or round according to left-to-right evaluation. The binary operation must accept the evolving accumulator and input reference values.

## Test/Build Signals
Build signals are template instantiation for input iterators and custom accumulator types. Test signals include empty ranges, single-pass iterators, custom binary operations, move-only-like accumulators where supported, and left-to-right order.
