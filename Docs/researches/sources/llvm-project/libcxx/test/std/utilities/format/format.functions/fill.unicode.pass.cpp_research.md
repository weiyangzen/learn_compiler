# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/fill.unicode.pass.cpp

## Purpose
This test verifies P2572R1 support for Unicode Scalar Values as `std::format` fill characters. It checks valid Unicode fill characters across UTF-8 code unit lengths and rejects invalid scalar values or malformed encodings in format specifiers.

## Important APIs and data structures
The main helpers are generic lambdas `check` and `check_exception`. `check` formats with `std::format` and compares the output with diagnostic-rich `TEST_REQUIRE`. `check_exception` calls `std::vformat` with `std::make_format_args<context_t<CharT>>` so invalid runtime format specifiers throw `std::format_error` and can be checked for exact libc++ diagnostic text.

## Control flow
`main` runs `test<char>()` and optionally `test<wchar_t>()`. `test<CharT>` first validates boundary Unicode fill characters, including NUL, ASCII DEL, multibyte values, and maximum valid scalar values. It then checks paper examples such as emoji fill, ASCII fill around emoji text, and no-padding behavior when the argument already exceeds width. The second half branches on `CharT`: narrow tests malformed UTF-8 byte sequences, while wide tests distinguish UTF-16 surrogate handling from UTF-32 invalid scalar values.

## Dependencies
The file depends on `<format>`, libc++ format common helpers, `make_string.h`, `string_literal.h`, `test_format_string.h`, and assertion/diagnostic macros. It uses feature macros including `TEST_HAS_NO_WIDE_CHARACTERS` and `TEST_SHORT_WCHAR` to tailor expectations for the platform's wide character representation.

## Integration points
The file targets the parser for fill-and-align format-spec fields, not just output formatting. It integrates with libc++ runtime format parsing through `std::vformat`, typed format argument contexts, and the shared test macro suite. The exact exception text ties this test directly to libc++ diagnostic wording.

## Risks
Fill parsing is easy to get wrong because a fill character may be more than one code unit, while the alignment marker follows it. Invalid surrogate or out-of-range handling differs between UTF-8, UTF-16, and UTF-32 paths. The test also relies on libc++-specific exception messages, so diagnostic wording changes can fail the test even when behavior is otherwise correct.

## Test/build signals
The test is unsupported before C++20, requires Unicode support, and is expected-failing when floating-point `to_chars` is missing. Passing signals are exact output equality for valid fill cases and exact `std::format_error::what()` strings for malformed Unicode scalar values.
