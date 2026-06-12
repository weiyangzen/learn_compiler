# Research: sources/llvm-project/libcxx/include/__ranges/owning_view.h

## Purpose
Implements `std::ranges::owning_view`, a view wrapper that owns a movable non-initializer-list range.

## Important APIs/Data Structures
`owning_view<_Rp>` stores `_Rp __r_` and derives from `view_interface`. It exposes `base()` overloads for lvalue/rvalue and const variants, plus forwarding `begin`, `end`, `empty`, `size`, and `data`.

## Control Flow
Construction moves a range into storage. Member accessors delegate directly to the corresponding `ranges::` CPO when concepts permit. Move construction and move assignment are defaulted; copy is not provided.

## Dependencies
Uses range concepts/accessors, `ranges::empty`, `ranges::size`, `ranges::data`, `enable_borrowed_range`, `view_interface`, and movable/default-initializable concepts.

## Integration Points
Used by `views::all` when adapting owning rvalue ranges. `enable_borrowed_range<owning_view<_Tp>>` mirrors the wrapped range, preserving borrowed behavior when safe.

## Risks
Borrowed-range propagation depends entirely on the wrapped type. Excluding `std::initializer_list` avoids dangling storage hazards. Const overloads only exist when the const wrapped range models `range`.

## Test/Build Signals
Available in C++20 and later. Tests should cover move-only ranges, initializer-list rejection, const and non-const forwarding, contiguous `data`, sized `size`, and borrowed-range propagation.
