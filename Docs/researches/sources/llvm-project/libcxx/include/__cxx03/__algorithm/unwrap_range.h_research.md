# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/unwrap_range.h

## Purpose
`unwrap_range.h` extends iterator unwrapping to ranges whose iterator and sentinel types may differ.

## Important APIs/Data Structures
It defines `__unwrap_range_impl`, `__unwrap_range(first,last)`, and `__rewrap_range(first, unwrapped_result)`. The helper returns pairs of unwrapped begin/end iterators where possible.

## Control Flow
The implementation tries to turn the sentinel into an iterator using `next(first,last)` and then delegates to `__unwrap_iter` for both endpoints. Rewrapping maps an unwrapped iterator result back relative to the original first iterator.

## Dependencies
It depends on `unwrap_iter`, config macros, `next`, `declval`, move utilities, and `pair`.

## Integration Points
This helper is used by algorithms that accept iterator/sentinel pairs internally but still want contiguous pointer optimization. It bridges classic iterator APIs with sentinel-aware internal overloads.

## Risks
Computing `next(first,last)` can be linear for non-sized sentinels, so callers need to account for cost. Rewrapping is only meaningful when the unwrapped iterator still corresponds to the same original range.

## Test/Build Signals
Build signals include successful deduction for same-type iterators and different sentinel types. Test signals include correct unwrapped endpoints, correct rewrapped result offsets, and no behavior change for non-contiguous iterators.
