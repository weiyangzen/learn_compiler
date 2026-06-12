# Research: sources/llvm-project/libcxx/include/__ranges/repeat_view.h

## Purpose
Implements C++23 `std::ranges::repeat_view` and `views::repeat`, producing a finite or infinite range that repeatedly yields one stored value.

## Important APIs/Data Structures
`repeat_view<_Tp, _Bound>` stores the repeated value in `__movable_box<_Tp>` and a bound or `unreachable_sentinel_t`. Its nested random-access `__iterator` stores a pointer to the value and a current index.

## Control Flow
Constructors initialize the value and optional bound, asserting nonnegative finite bounds. `begin()` returns index zero; finite `end()` returns an iterator at the bound, while infinite `end()` returns `unreachable_sentinel`. Iterator arithmetic changes only the index and always dereferences to the same stored value.

## Dependencies
Uses C++23 range concepts, `iota_view` integer-like helpers, `__movable_box`, unreachable sentinel, tuple/piecewise construction, assertions, and `view_interface`.

## Integration Points
`views::repeat` creates the view. `take_view` and `drop_view` are friends for repeat-specific optimizations. `__is_repeat_specialization` lets other adaptors detect the type.

## Risks
Finite bounds and iterator arithmetic depend on signed/integer-like difference handling. Negative bounds are assertion-checked but still undefined by the standard. Infinite ranges must not accidentally expose finite size/end operations.

## Test/Build Signals
Available only in C++23 and later. Tests should cover infinite and finite repeat, move-only values, piecewise construction, random-access arithmetic, negative-bound assertions, `views::take(repeat)`, and feature gating.
