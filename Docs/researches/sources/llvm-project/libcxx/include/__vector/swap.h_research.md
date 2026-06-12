# Research: sources/llvm-project/libcxx/include/__vector/swap.h

## Purpose
Defines the non-member `swap` overload for `std::vector`.

## Important APIs/Data Structures
`swap(vector<T, Alloc>&, vector<T, Alloc>&)` calls the member `swap` and carries the vector-specific noexcept/constexpr annotations.

## Control Flow
The function delegates directly to `x.swap(y)`.

## Dependencies
Includes vector forward declarations and config macros.

## Integration Points
Allows ADL and `std::swap` customization for vector without exposing full implementation in generic contexts.

## Risks
Noexcept must match member swap, including allocator propagation/equality rules. It must not accidentally use element-wise generic swap.

## Test/Build Signals
Runtime tests should verify storage exchange, allocator-sensitive behavior, noexcept traits, ADL usage, and constexpr gates.
