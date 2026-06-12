# Research: sources/llvm-project/libcxx/include/__cxx03/__numeric/inner_product.h

## Purpose
Implements `std::inner_product`, combining two ranges into a single accumulated value.

## Important APIs/Data Structures
`inner_product(InputIterator1 first1, InputIterator1 last1, InputIterator2 first2, T init)` and the overload with separate accumulation and product operations are provided.

## Control Flow
The algorithm walks the first range and a parallel second range. Each step computes `*first1 * *first2` or `op2(*first1, *first2)`, then folds that into `init` with `+` or `op1`, finally returning the accumulator.

## Dependencies
Depends on `__config` and move utilities for accumulator forwarding in newer modes.

## Integration Points
Exposed by `<numeric>` for dot products and generalized pairwise reductions over two input sequences.

## Risks
The second range must be at least as long as the first; the algorithm cannot check bounds. Floating point and integer results are order-sensitive, and custom operations must tolerate accumulator/value categories used by the implementation.

## Test/Build Signals
Build signals are instantiation with two input iterator types and custom operation objects. Test signals include empty first range, differing iterator categories, custom operations, overflow/rounding-sensitive order, and second-range length preconditions in debug tests where applicable.
