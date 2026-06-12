# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/compare.cc

## Purpose
Checks C++20 equality and inequality comparison operators for `std::to_chars_result`.

## Important APIs/data structures
- `std::to_chars_result`.
- Comparison operators `==` and `!=`.
- Pointer field `ptr` and error-code field `ec`.

## Control flow
- `test01()` initializes two default results and verifies reflexive and symmetric equality.
- It mutates `ptr` and `ec` fields in stages, checking when equality should flip to inequality and when matching fields restore equality.
- `main()` runs `test01()`.

## Dependencies
- Public header: `<charconv>`.
- Testsuite header: `testsuite_hooks.h`.

## Integration points
- Covers the small utility type returned throughout the rest of the `to_chars` tests.
- Important for generic code that compares conversion results in C++20 mode.

## Risks
- Only equality semantics are tested; no ordering or structured binding usage is involved.
- Uses a trivial local array for pointer differentiation, which is sufficient but narrow.

## Test/build signals
- `// { dg-do run { target c++20 } }`.
- Runtime `VERIFY` failures indicate broken generated/defaulted comparisons for `to_chars_result`.
