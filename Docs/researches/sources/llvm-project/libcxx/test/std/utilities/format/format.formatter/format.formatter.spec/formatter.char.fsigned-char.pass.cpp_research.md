# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.char.fsigned-char.pass.cpp

## Purpose
This test validates `std::formatter<char, CharT>` behavior when plain `char` is signed, especially the P2909R4 integer-presentation behavior for code units.

## Important APIs/Data Structures
The tested type is `std::formatter<ArgumentT, CharT>` with `ArgumentT` as `char`. It checks default/`c` character presentation, C++23 debug `?` presentation, and integer presentations `b`, `B`, `d`, `o`, `x`, and `X`.

## Control Flow
The test is compiled with `-fsigned-char`. Helpers parse the supplied spec, format the character, and compare output with `TEST_REQUIRE`. The value matrix includes `0`, ASCII letters, `0x80`, `0xff`, and signed values such as `char(-128)` and `char(-1)`.

## Dependencies
It includes `<format>`, `<cassert>`, `<concepts>`, `<iterator>`, `<type_traits>`, and helper headers `test_format_context.h`, `test_macros.h`, `make_string.h`, `assert_macros.h`, and `concat_macros.h`.

## Integration Points
This test complements the unsigned-char variant and protects compiler-flag-dependent formatter semantics. It uses wide formatting contexts when available.

## Risks
Signedness bugs are easy if implementation promotes `char` to `int` too early or treats code units as signed numeric values. Unicode/debug output is gated by Unicode and wide-character availability.

## Test/Build Signals
Success is runtime assertion success under `-fsigned-char`. Integer presentations for negative `char` values must format as the corresponding unsigned code-unit values such as `128`, `255`, `80`, and `ff`.
