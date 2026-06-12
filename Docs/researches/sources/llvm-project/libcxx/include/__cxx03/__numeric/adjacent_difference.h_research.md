# Research: sources/llvm-project/libcxx/include/__cxx03/__numeric/adjacent_difference.h

## Purpose
Implements `std::adjacent_difference`, producing first-element and pairwise difference/output transforms.

## Important APIs/Data Structures
`adjacent_difference(InputIterator first, InputIterator last, OutputIterator result)` and the binary-operation overload are the main APIs.

## Control Flow
For a non-empty range, the first input value is copied to output. The algorithm then keeps the previous input value, reads the current value, writes `current - previous` or `binary_op(current, previous)`, and advances until the range ends.

## Dependencies
Depends on `__config`, iterator support, and move utilities in modes where previous/current values are moved into operations.

## Integration Points
Exposed through `<numeric>` for prefix-analysis style algorithms and used by clients that transform consecutive input relationships into an output range.

## Risks
The algorithm stores values by input value type, so proxy iterators and expensive copies can matter. Overlapping input/output is only safe for standard-permitted patterns; operation order must preserve the old previous value.

## Test/Build Signals
Build signals are instantiation with input/output iterators and custom operations. Test signals include empty range, one element, in-place operation, custom non-subtraction operation, proxy iterators, and left-to-right output order.
