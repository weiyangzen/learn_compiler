# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/end.pass.cpp

## Purpose
Covers `lazy_split_view::end()` overload selection for common, non-common, const, and non-const bases.

## Important APIs/Data Structures
Defines `ForwardViewCommonIfConst` and `ForwardViewNonCommonRange`; uses `ForwardView`, `ForwardDiffView`, and local iterator helpers.

## Control Flow
The test inspects whether end returns an outer iterator or `std::default_sentinel_t`, and whether returned outer iterators use const or non-const element references under simple-view and common-range combinations.

## Dependencies
Depends on `<ranges>`, `<utility>`, assertions, `test_iterators.h`, `test_range.h`, and local `types.h`.

## Integration Points
Integrates end overload constraints with `forward_range`, `common_range`, and simple-view logic.

## Risks
Risks include returning an iterator for non-common non-const bases, choosing the wrong constness for outer iterators, or disabling valid const end paths.

## Test/Build Signals
Unsupported before C++20; runtime and `static_assert(test())` validate type selection.
