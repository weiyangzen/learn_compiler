# Research: sources/llvm-project/libcxx/include/__ranges/common_view.h

## Purpose
Implements `std::ranges::common_view`, adapting a non-common view into a range whose iterator and sentinel have one common type.

## Important APIs/Data Structures
`common_view<_View>` stores `_View __base_`, exposes `base`, `begin`, `end`, and `size`, and uses `common_iterator<iterator_t<_View>, sentinel_t<_View>>` when needed. It has a deduction guide, borrowed-range propagation, and `views::common` CPO.

## Control Flow
For random-access sized views, `begin` returns the base begin and `end` computes `begin + size`. Otherwise both begin and end are wrapped in `common_iterator`. The CPO returns `views::all` unchanged for already common ranges and constructs `common_view` otherwise.

## Dependencies
Uses `common_iterator`, range access, concepts, size CPO, `views::all`, range adaptor support, and borrowed-range customization.

## Integration Points
Used in pipelines when algorithms require `common_range`. Borrowed status follows the base view.

## Risks
The random-access sized fast path assumes `begin + size` is valid and cheaper than wrapping. Const overloads must match const range capabilities. Incorrect CPO overload ordering could wrap already-common ranges unnecessarily.

## Test/Build Signals
Tests should cover common and non-common bases, random-access sized fast path, const and non-const begin/end, sized ranges, borrowed propagation, and pipe syntax.
