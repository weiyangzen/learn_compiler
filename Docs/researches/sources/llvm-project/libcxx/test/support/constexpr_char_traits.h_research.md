# Research: sources/llvm-project/libcxx/test/support/constexpr_char_traits.h

## Purpose
Implements a constexpr-friendly `char_traits` replacement for testing strings and string-like types during constant evaluation, including overlap-safe moves that avoid undefined pointer comparisons.

## Important APIs/data structures
`is_pointer_in_range` detects whether a pointer belongs to a range by equality iteration. `constexpr_char_traits<CharT>` supplies standard `char_traits` typedefs and operations: `assign`, `eq`, `lt`, `compare`, `length`, `find`, `move`, `copy`, `assign`, `not_eof`, `to_char_type`, `to_int_type`, `eq_int_type`, and `eof`.

## Control flow
`compare`, `length`, `find`, and `assign` use simple loops. `move` copies forward if the source begins inside the destination range, otherwise copies backward. `copy` asserts non-overlap only outside constant evaluation, avoiding invalid unrelated pointer ordering in constexpr contexts.

## Dependencies
Uses `<string>`, `<cassert>`, `<cstddef>`, and `test_macros.h`.

## Integration points
Used by libc++ string tests that need a custom traits type usable in constant expressions and deliberately omits `comparison_category` so C++20 string comparisons use weak ordering.

## Risks
The `int_type` is always `int`, which is appropriate for tests but not a complete general-purpose traits model for every character domain. `copy` still depends on callers obeying non-overlap preconditions.

## Test/build signals
Constexpr string tests compile only if operations avoid forbidden constant-evaluation behavior. Runtime assertions catch overlapping `copy` calls in non-constexpr execution.
