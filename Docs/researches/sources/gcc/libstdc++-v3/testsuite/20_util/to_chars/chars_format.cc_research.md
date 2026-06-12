# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/chars_format.cc

## Purpose
Compile-time validation that `std::chars_format` behaves as the required bitmask enum type.

## Important APIs/data structures
- `std::chars_format` and enumerators `scientific`, `fixed`, `hex`, `general`.
- Bitwise operators `~`, `&`, `|`, `^`.
- `std::is_enum_v`.

## Control flow
- Defines aliases `none` and `all` from `std::chars_format`.
- A set of `static_assert`s verifies disjoint flags, `general` composition, and operator sanity for each bitwise operation.

## Dependencies
- Public header: `<charconv>`.

## Integration points
- Supports all floating-point `to_chars` tests by locking down the enum/bitmask API they use.
- Pure interface test with no runtime dependency.

## Risks
- Only enum algebra is tested; no formatting functions are invoked.
- If implementation-specific extra flags were ever added internally, this test would need careful review.

## Test/build signals
- `// { dg-do compile { target c++17 } }`.
- All behavior is captured by `static_assert`s.
