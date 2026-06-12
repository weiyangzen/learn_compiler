# Research: sources/llvm-project/libcxx/include/__ranges/size.h

## Purpose
Implements `ranges::size`, `ranges::ssize`, and the `disable_sized_range` customization variable.

## Important APIs/Data Structures
`disable_sized_range<T>` defaults false. Internal concepts select array size, member `.size()`, ADL `size(t)`, or sized-sentinel difference. `__size::__fn` and `__ssize::__fn` are exported as inline CPO objects.

## Control Flow
`ranges::size` returns array extent first, then integer-like member size, then integer-like ADL size, then unsigned conversion of `end - begin` for forward ranges with sized sentinels. `ssize` converts `ranges::size` to a signed type at least as wide as `ptrdiff_t`.

## Dependencies
Uses range access, iterator/sentinel concepts, integer-like traits, class-or-enum ADL gating, signed/unsigned type traits, and `_LIBCPP_AUTO_CAST`.

## Integration Points
Many views forward `size()` through this CPO, and `sized_range` detection depends on it. Users can opt out through `disable_sized_range`.

## Risks
ADL and member priority must match the standard. Difference fallback requires forward iteration to avoid consuming input ranges. Signed conversion in `ssize` must avoid narrowing below `ptrdiff_t`.

## Test/Build Signals
Available in C++20 and later. Tests should cover arrays, member size, ADL size, disabled sized range, sized sentinel fallback, non-forward rejection, and `ssize` signed type selection.
