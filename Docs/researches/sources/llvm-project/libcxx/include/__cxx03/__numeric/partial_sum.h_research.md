# Research: sources/llvm-project/libcxx/include/__cxx03/__numeric/partial_sum.h

## Purpose
Implements `std::partial_sum`, writing running totals or generalized prefix folds.

## Important APIs/Data Structures
`partial_sum(InputIterator first, InputIterator last, OutputIterator result)` and the binary-operation overload are provided.

## Control Flow
For a non-empty range, the first value seeds the accumulator and is written to output. Each later input updates the accumulator with `acc + *it` or `binary_op(acc, *it)`, writes the new accumulator, and continues.

## Dependencies
Depends on `__config`, iterator/value handling, and move utilities in modes where the accumulator can be moved into operations or output.

## Integration Points
Exposed through `<numeric>` for prefix sums and generalized scan-like operations in pre-scan APIs.

## Risks
The accumulator type is the input value type, which can overflow or lose precision. In-place operation requires the implementation to preserve the old input value before writing the output.

## Test/Build Signals
Build signals are instantiation with input and output iterators. Test signals include empty and one-element ranges, in-place operation, custom binary operations, non-commutative operations, proxy iterators, and left-to-right accumulation.
