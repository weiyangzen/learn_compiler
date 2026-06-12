# Research: sources/llvm-project/libcxx/include/__ranges/elements_of.h

## Purpose
Defines the C++23 `std::ranges::elements_of` wrapper used by coroutine generators and range-yielding facilities to identify a nested range and allocator.

## Important APIs/Data Structures
`elements_of<_Range, _Allocator>` stores `_Range range` and `[[no_unique_address]] _Allocator allocator`. Deduction guides select `allocator<byte>` by default or preserve a supplied allocator.

## Control Flow
Construction forwards the range and optional allocator into the aggregate-like data members. There is no iteration logic in this header.

## Dependencies
Uses `byte`, `allocator`, range concepts, forwarding utilities, and libc++ configuration.

## Integration Points
Intended for C++23 range generator integration where yielding `elements_of` signals flattening/yielding all elements of a range. It depends on `_Range` modeling `input_range`.

## Risks
Allocator type defaults and no-unique-address layout are ABI-sensitive for consumers. Since it stores the range by value, lifetime and move semantics follow `_Range`.

## Test/Build Signals
Compile tests should cover deduction with only a range, range plus allocator, non-input-range rejection, member accessibility, and object layout expectations where ABI tests exist.
