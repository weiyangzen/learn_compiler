# Research: sources/llvm-project/libcxx/include/__ranges/ref_view.h

## Purpose
Implements `std::ranges::ref_view`, a non-owning view over an existing range.

## Important APIs/Data Structures
`ref_view<_Range>` stores `_Range* __range_`. It exposes `base()`, `begin`, `end`, `empty`, `size`, and `data` by delegating to the referenced range.

## Control Flow
Construction accepts an object convertible through the internal `__fun` helper to `_Range&`, rejecting temporaries that would dangle. Accessors dereference the stored pointer and invoke the corresponding `ranges::` CPO.

## Dependencies
Uses range concepts/accessors, data/empty/size CPOs, enable-borrowed-range, view interface, `addressof`, and `convertible_to`.

## Integration Points
`views::all` and `ranges::to` use `ref_view` to adapt lvalue ranges without ownership. `enable_borrowed_range<ref_view<_Tp>>` is always true.

## Risks
The view is only as valid as the referenced range lifetime. The construction helper is central to rejecting rvalues; weakening it can introduce dangling references.

## Test/Build Signals
Available in C++20 and later. Tests should cover lvalue-only construction, borrowed-range true, forwarding of sized/contiguous/empty operations, const behavior, and CTAD.
