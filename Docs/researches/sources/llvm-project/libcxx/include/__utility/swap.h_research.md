# Research: sources/llvm-project/libcxx/include/__utility/swap.h

## Purpose
Implements `std::swap` for objects and arrays.

## Important APIs/Data Structures
Primary `swap(T&, T&)` is enabled when `T` is move-constructible and move-assignable; array overload swaps each element when element type is swappable.

## Control Flow
Object swap move-constructs a temporary, move-assigns `x` from `y`, then move-assigns `y` from the temporary. Array swap iterates over indices and calls `swap` recursively.

## Dependencies
Uses constructibility/assignability/noexcept/swappability traits, `move`, `size_t`, and config macros.

## Integration Points
Public `<utility>` functionality and ADL-friendly building block for containers, pair, tuple, and algorithms.

## Risks
Noexcept specification must track element operations. Recursive array swapping must preserve ADL behavior and avoid conflicts with user overloads.

## Test/Build Signals
Runtime/compile tests should cover move-only types, throwing operations, arrays, ADL interaction, noexcept, constexpr, and SFINAE disabling.
