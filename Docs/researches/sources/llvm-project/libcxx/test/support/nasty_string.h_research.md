# Research: sources/llvm-project/libcxx/test/support/nasty_string.h

## Purpose
Creates a string character type that blocks direct character operations so string tests can prove implementations route through `char_traits`.

## Important APIs/Data Structures
In C++20 and later, `nasty_char` deletes comparison, unary arithmetic, and address-of patterns. `nasty_char_traits` implements the required character-traits operations, `nasty_string` aliases `std::basic_string<nasty_char, nasty_char_traits>`, and `CONVERT_TO_CSTRING` handles literal conversion.

## Control Flow
Trait functions implement compare, length, find, move, copy, assign, EOF conversion, and int/char conversion directly on the stored `char c` member.

## Dependencies
Depends on `<algorithm>`, `<cstddef>`, `<string>`, `<type_traits>`, `make_string.h`, `test_macros.h`, and `constexpr_char_traits.h`.

## Integration Points
String, ranges, and formatting tests include this helper when validating char-traits dispatch and proxy-like character handling.

## Risks
Only available in C++20 and later. Pointer-overlap checks are constrained during constant evaluation to avoid comparing unrelated pointers.

## Test/Build Signals
Compile failures usually indicate direct use of blocked character operations; runtime assertions validate trait behavior.
