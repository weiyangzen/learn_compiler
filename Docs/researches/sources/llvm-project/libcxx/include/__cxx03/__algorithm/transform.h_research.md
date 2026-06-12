# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/transform.h

## Purpose
`transform.h` implements C++03 `std::transform` for unary and binary transformations.

## Important APIs/Data Structures
The public APIs are `transform(first,last,result,op)` and `transform(first1,last1,first2,result,binary_op)`, both returning the advanced output iterator.

## Control Flow
The unary overload walks the input range, applies the operation to `*first`, writes to `*result`, and advances both iterators. The binary overload walks the first range while advancing a second input iterator and writes `binary_op(*first1,*first2)` to the output.

## Dependencies
The header depends only on libc++ config support because the algorithm is expressed directly in terms of iterator operations and assignments.

## Integration Points
It is exposed through `<algorithm>` and acts as a basic building block for user transformations. It makes no policy dispatch calls, so it is a straightforward classic algorithm implementation.

## Risks
The binary overload assumes the second input range and output range are long enough. In-place transformations depend on operation side effects and range overlap satisfying the standard's requirements.

## Test/Build Signals
Build signals are broad iterator-category instantiation. Test signals include correct output iterator return, unary and binary operation invocation counts, support for proxy output iterators, and correct behavior on empty ranges.
