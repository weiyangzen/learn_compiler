# Research: sources/llvm-project/libcxx/include/__utility/cmp.h

## Purpose
Implements C++20 integer comparison helpers that avoid signed/unsigned comparison bugs.

## Important APIs/Data Structures
`cmp_equal`, `cmp_not_equal`, `cmp_less`, `cmp_greater`, `cmp_less_equal`, `cmp_greater_equal`, and `in_range<T>(u)` are constrained to signed or unsigned integer types.

## Control Flow
Each comparison first handles same-signedness, then promotes small operands to `int` or `long long` when safe, then handles mixed signedness by rejecting negative signed values or converting to unsigned counterparts.

## Dependencies
Uses integer concepts, `is_signed`, `make_unsigned`, and `numeric_limits` through included headers.

## Integration Points
Public `<utility>` C++20 API and a safer foundation for range checks across integer domains.

## Risks
Only integer types are accepted. Promotion logic must avoid narrowing and preserve behavior for extended integer widths.

## Test/Build Signals
Runtime/constexpr tests should cover negative signed values, boundary min/max, same-signedness, mixed widths, and `in_range` success/failure cases.
