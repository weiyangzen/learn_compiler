# Research: sources/gcc/libstdc++-v3/testsuite/tr2/dynamic_bitset/string.cc

## Purpose
This file validates string-based construction of `std::tr2::dynamic_bitset`, including the default `'0'/'1'` interpretation and alternate user-supplied zero/one characters with substring selection.

## Important APIs/Data Structures
- `std::tr2::dynamic_bitset<>`.
- String constructor overloads, `operator[]`, and `VERIFY`.
- `std::string` input with custom character mapping.

## Control Flow
- `test_string_ctor()` constructs from `"101001"` and checks bit positions individually.
- `test_alt_chars()` constructs from a substring of `"xOIOIOIOx"` using `'I'` as one and `'O'` as zero, then checks all six resulting bits.
- `main()` runs both tests.

## Dependencies
- Includes `<tr2/dynamic_bitset>`, `<string>`, and `<testsuite_hooks.h>`.

## Integration Points
- Serves as a parser-level test for dynamic-bitset string constructors.
- The per-index assertions implicitly verify the library's bit ordering convention from string input.

## Risks
- Invalid-input behavior is not exercised.
- The test only uses short strings, so performance or long-input edge cases remain uncovered.

## Test/Build Signals
- `dg-do run { target c++11 }`.
- Failing assertions point to parsing, substring-offset, or bit-order regressions.
