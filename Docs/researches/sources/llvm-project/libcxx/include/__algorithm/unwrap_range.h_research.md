# Research: sources/llvm-project/libcxx/include/__algorithm/unwrap_range.h

## Purpose
Extends iterator unwrapping to iterator/sentinel ranges, returning unwrapped begin/end pairs and rewrapping final positions back into the original iterator type.

## Important APIs/Data Structures
Defines `__unwrap_range` and `__rewrap_range` overloads for same-type iterator pairs and iterator/sentinel pairs. Important structures are `pair`, iterator/sentinel concepts, `is_same`, and `__unwrap_iter` helpers.

## Control Flow
If iterator and sentinel are the same type, both are unwrapped directly. If they differ but are sized, the last iterator is synthesized from `first + (last - first)` before unwrapping. Otherwise the original pair is returned. Rewrap delegates to `__rewrap_iter` when unwrapping occurred.

## Dependencies
Depends on `unwrap_iter`, iterator concepts, type traits, declval, move, and pair.

## Integration Points
Supports ranges algorithms that want optimized contiguous/pointer paths while accepting sentinels. It bridges classic iterator unwrapping with C++20 ranges sentinel forms.

## Risks
Sized sentinel arithmetic must not be used for unsized pairs. Rewrap type selection must match the original iterator/sentinel relationship. Losing sentinel identity can break returned result positions.

## Test/Build Signals
Tests should cover same-type ranges, sized sentinel ranges, unsized sentinel ranges, contiguous wrapped iterators, and algorithms returning positions after unwrapped processing.
