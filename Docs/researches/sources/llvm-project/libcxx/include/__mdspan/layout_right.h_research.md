# Research: sources/llvm-project/libcxx/include/__mdspan/layout_right.h

## Purpose
Implements `layout_right::mapping`, the row-major default mdspan layout policy.

## Important APIs/Data Structures
Defines mapping aliases, constructors, `extents`, `required_span_size`, `operator()`, static/runtime layout property predicates, `stride`, and equality.

## Control Flow
Construction stores extents after representability checks. Offset calculation folds indices so the rightmost index varies fastest. Stride multiplies extents to the right of the queried rank.

## Dependencies
Uses `extents`, `size_t`, `addressof`, constructibility/convertibility traits, integer sequences, and assertions.

## Integration Points
This is mdspan's default layout policy through `mdspan`'s template default.

## Risks
Row-major formula regressions would affect most default mdspan users. Required-span overflow checks are important for both static and dynamic extents.

## Test/Build Signals
Tests should cover default mdspan layout, offsets and strides for several ranks, zero extents, conversion from layout mappings, equality, and overflow cases.
