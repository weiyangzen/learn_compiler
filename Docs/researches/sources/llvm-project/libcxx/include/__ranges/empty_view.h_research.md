# Research: sources/llvm-project/libcxx/include/__ranges/empty_view.h

## Purpose
Implements `std::ranges::empty_view` and `views::empty`, a zero-length view of an object type.

## Important APIs/Data Structures
`empty_view<_Tp>` inherits `view_interface` and exposes static `begin`, `end`, `data`, `size`, and `empty`. It requires `is_object_v<_Tp>`, returns null pointers for iteration/data, and specializes `enable_borrowed_range` to true.

## Control Flow
All operations are constexpr static and return fixed empty values: null pointers, size zero, or true.

## Dependencies
Uses size type, `enable_borrowed_range`, `view_interface`, and object type traits.

## Integration Points
Used by adaptors for empty cases such as `views::adjacent<0>` and `views::drop` over empty views. The variable template `views::empty<T>` provides a convenient singleton.

## Risks
Only object types are allowed; function or reference element types must be rejected. Null pointer begin/end are valid only because the range is empty and should not be dereferenced.

## Test/Build Signals
Tests should verify object-type constraints, `begin == end == nullptr`, `data == nullptr`, size and empty results, borrowed-range true, and `views::empty<T>` availability.
