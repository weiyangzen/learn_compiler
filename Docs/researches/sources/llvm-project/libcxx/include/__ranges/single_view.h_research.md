# Research: sources/llvm-project/libcxx/include/__ranges/single_view.h

## Purpose
Implements `std::ranges::single_view` and `views::single`, a one-element contiguous view.

## Important APIs/Data Structures
`single_view<_Tp>` stores the element in `__movable_box<_Tp>`. It returns raw pointers from `begin`, `end`, and `data`, and reports static `empty() == false` and `size() == 1`.

## Control Flow
Constructors initialize the stored value from const reference, rvalue, or in-place arguments. Iteration is pointer-based from `data()` to `data() + 1`.

## Dependencies
Uses `__movable_box`, range adaptor closure support, `view_interface`, object and construction concepts, and size/difference typedef support.

## Integration Points
Used by split and lazy-split constructors that split by a single element. `views::single` is a closure-like CPO and CTAD maps a value to `single_view<T>`.

## Risks
C++20 requires copy-constructible elements while C++23 permits move-constructible elements. Pointer iterators expose contiguous semantics, so storage lifetime and address stability matter.

## Test/Build Signals
Available in C++20 and later. Tests should cover value/rvalue/in-place construction, move-only behavior in C++23, pointer iteration, size/data/empty, and use as split pattern.
