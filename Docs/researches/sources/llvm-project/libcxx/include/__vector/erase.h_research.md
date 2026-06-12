# Research: sources/llvm-project/libcxx/include/__vector/erase.h

## Purpose
Implements C++20 non-member `std::erase` and `std::erase_if` for vector.

## Important APIs/Data Structures
`erase(vector<T, Alloc>&, const U&)` removes equal elements; `erase_if(vector<T, Alloc>&, Predicate)` removes elements matching a predicate and returns the count removed.

## Control Flow
Both functions save the original size, use `std::remove` or `std::remove_if` to partition kept elements, call member `erase` on the trailing removed range, and return the size difference.

## Dependencies
Uses remove algorithms, vector forward declaration, config macros, and undef macro handling.

## Integration Points
Public `<vector>` convenience APIs layered on top of existing vector iterators and member erase.

## Risks
Iterator/proxy behavior for `vector<bool>` and predicate side effects must follow algorithm semantics. Return count must use original size before erasing.

## Test/Build Signals
Runtime/constexpr tests should cover no removals, all removals, partial removals, custom predicates, vector<bool>, and returned counts.
