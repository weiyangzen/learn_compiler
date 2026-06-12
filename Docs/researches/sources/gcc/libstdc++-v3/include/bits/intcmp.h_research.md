# Research: sources/gcc/libstdc++-v3/include/bits/intcmp.h

## Purpose
This internal C++20 header implements the standard integer comparison utilities `cmp_equal`, `cmp_not_equal`, `cmp_less`, `cmp_greater`, `cmp_less_equal`, `cmp_greater_equal`, and `in_range`. Its main role is to provide safe signed/unsigned comparisons without the usual implicit-conversion pitfalls.

## Important APIs/data structures
- `cmp_equal(_Tp, _Up)` compares two integer values while accounting for differing signedness.
- `cmp_less(_Tp, _Up)` performs order comparison with explicit negative checks before unsigned conversion.
- `cmp_not_equal`, `cmp_greater`, `cmp_less_equal`, and `cmp_greater_equal` are thin compositions built on `cmp_equal` / `cmp_less`.
- `in_range<_Res>(_Tp)` checks whether an integer value can be represented by another integer type, using `__gnu_cxx::__int_traits` for min/max bounds.

## Control flow
- Every entry point first `static_assert`s that both operands are signed-or-unsigned integer types.
- `cmp_equal` and `cmp_less` use `if constexpr` to split behavior into:
  - same signedness: compare directly,
  - signed lhs vs unsigned rhs: reject negative lhs before unsigned cast,
  - unsigned lhs vs signed rhs: reject negative rhs before unsigned cast.
- `cmp_greater` and the non-strict variants intentionally reuse `cmp_less` to keep the signedness logic centralized.
- `in_range` branches on signedness relationships and then compares against either `__int_traits<_Res>::__min/__max` or unsigned-converted maxima.

## Dependencies
- The header is gated by `__glibcxx_integer_comparison_functions`.
- It includes `<type_traits>` and GNU numeric traits from `<ext/numeric_traits.h>`.
- It depends on internal trait `__is_signed_or_unsigned_integer`.

## Integration points
- Public standard exposure is through the `<utility>` family of integer comparison functions in C++20 and later.
- Any library component wanting constexpr-safe mixed-signedness comparisons can rely on these helpers instead of open-coding casts.
- `in_range` is especially relevant for bounds-sensitive generic code and range/iterator logic elsewhere in the standard library.

## Risks
- The API intentionally excludes non-integer arithmetic types; template misuse triggers hard compile-time errors.
- Correctness depends on the library’s internal integer traits matching compiler/platform realities for exotic integral types.
- The logic is compact but easy to break if future changes introduce implicit conversions before the negative checks.

## Test/build signals
- Because the file is pure `constexpr` inline logic, compilation and constant-evaluation tests are the main signals.
- Coverage should include every signedness combination, negative boundary values, maxima/minima, and `in_range` behavior across narrower/wider signed and unsigned targets.
- The `__glibcxx_integer_comparison_functions` gate means build coverage must include feature-enabled C++20 configurations specifically.
