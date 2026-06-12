# Research: sources/llvm-project/libcxx/include/__ranges/as_rvalue_view.h

## Purpose
Implements C++23 `views::as_rvalue`, exposing a range through move iterators so dereferencing yields rvalue references where possible.

## Important APIs/Data Structures
`as_rvalue_view<_View>` stores `_View __base_` and exposes `base`, `begin`, `end`, and `size`. It uses `move_iterator` and `move_sentinel`, has a deduction guide, borrowed-range propagation, and an adaptor CPO.

## Control Flow
`begin` wraps `ranges::begin(base)` in `move_iterator`. `end` returns a `move_iterator` for common ranges or `move_sentinel` otherwise. The CPO has an optimization overload that returns `views::all(range)` unchanged when the range's rvalue reference type is already the same as its reference type.

## Dependencies
Uses move iterator/sentinel, range concepts, access and size CPOs, `views::all`, range adaptor support, and borrowed-range customization.

## Integration Points
Available as `ranges::views::as_rvalue` and composes in pipelines. Borrowed-range status follows the base view.

## Risks
The identity overload must not steal ownership or change type when references are already rvalues. Returning move iterators for const ranges can expose const rvalue references, not mutable moves. Iterator lifetime follows the stored base.

## Test/Build Signals
Tests should cover lvalue and rvalue ranges, common and non-common sentinels, const iteration, sized ranges, identity optimization, borrowed propagation, and pipe syntax.
