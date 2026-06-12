# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.char.funsigned-char.pass.cpp

## Purpose
This test validates `std::formatter<char, CharT>` behavior when plain `char` is unsigned, matching P2909R4 code-unit integer formatting expectations.

## Important APIs/Data Structures
The central type is `std::formatter<ArgumentT, CharT>`. The matrix covers character/default presentation, `c`, C++23 debug `?`, and numeric presentations `b`, `B`, `d`, `o`, `x`, and `X`.

## Control Flow
The file is compiled with `-funsigned-char`. Helper functions parse and format test values, then compare the result. It checks high-bit code units `char(128)` and `char(255)` alongside ASCII and small numeric values.

## Dependencies
It includes `<format>`, `<cassert>`, `<concepts>`, `<iterator>`, `<type_traits>`, and local helpers for context creation, strings, assertions, and concatenated failure output.

## Integration Points
Together with the signed-char test, this ensures libc++ char formatting is independent of target/compiler `char` signedness except for the value construction model.

## Risks
Unsigned code units can be accidentally treated as signed after promotion or during debug escaping. Numeric output must reflect code-unit values, not implementation-defined signed interpretations.

## Test/Build Signals
Success is runtime assertion success under `-funsigned-char` for `char` and optional `wchar_t` contexts. High-bit values must produce outputs like `128`, `255`, `80`, and `ff`.
