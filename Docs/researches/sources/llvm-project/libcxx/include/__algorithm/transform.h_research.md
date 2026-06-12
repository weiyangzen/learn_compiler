# Research: sources/llvm-project/libcxx/include/__algorithm/transform.h

## Purpose
Implements unary and binary `std::transform`, applying an operation to input ranges and writing results to an output range.

## Important APIs/Data Structures
Defines public unary `transform(first,last,result,op)` and binary `transform(first1,last1,first2,result,binary_op)`. Key structures are input/output iterators and callable operation objects.

## Control Flow
The unary overload loops over `[first,last)`, assigns `op(*first)` to `*result`, and advances both iterators. The binary overload similarly advances the first input range, second input iterator, and output iterator together while assigning `binary_op(*first1,*first2)`.

## Dependencies
Depends on libc++ config and utility move/forwarding support as needed by the header.

## Integration Points
Public `<algorithm>` primitive used broadly by user code and by tests for iterator and callable compatibility. It intentionally keeps no internal result wrapper for the classic API.

## Risks
The function does not validate second-range length in the binary form, so caller preconditions matter. Operation side effects and overlapping output follow standard transform rules. Return iterator must be the final output position.

## Test/Build Signals
Tests should cover unary/binary forms, move-only callables, proxy output iterators, overlapping allowed patterns, constexpr use, and returned iterator advancement.
