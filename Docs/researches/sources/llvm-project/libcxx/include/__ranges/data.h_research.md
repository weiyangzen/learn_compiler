# Research: sources/llvm-project/libcxx/include/__ranges/data.h

## Purpose
Defines the C++20 `ranges::data` and `ranges::cdata` customization point objects for obtaining a pointer to contiguous range storage.

## Important APIs/Data Structures
The header defines detection concepts for member `.data()` returning a pointer-to-object and fallback via `ranges::begin` constrained to `contiguous_iterator`. Inline CPOs are `ranges::data` and `ranges::cdata`.

## Control Flow
`ranges::data` first uses a borrowed member `data()` result. If unavailable, it calls `std::to_address(ranges::begin(t))` for borrowed contiguous ranges. `cdata` casts to const lvalue or const rvalue and delegates to `ranges::data`.

## Dependencies
Uses class-or-enum detection, iterator concepts and traits, pointer traits, `ranges::access`, object/pointer/reference traits, and `_LIBCPP_AUTO_CAST`.

## Integration Points
`contiguous_range` in `concepts.h` depends on this CPO. Many containers and views expose data through this mechanism.

## Risks
Borrowed-range checks prevent unsafe rvalue data access unless opted in. Member `.data()` has priority over contiguous iterator fallback, so unusual member return types can reject a type. `to_address` fallback is intentionally constrained to contiguous iterators.

## Test/Build Signals
Tests should cover arrays or spans with member data, contiguous iterator fallback, non-contiguous ranges rejection, const data, borrowed rvalues, and types with invalid `.data()` members.
