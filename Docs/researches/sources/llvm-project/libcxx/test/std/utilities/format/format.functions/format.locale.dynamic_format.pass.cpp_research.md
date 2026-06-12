# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format.locale.dynamic_format.pass.cpp

## Purpose
This test validates the locale overloads of `std::format` when supplied with runtime strings through `std::dynamic_format`. It exercises `std::format(std::locale(), std::dynamic_format(fmt), args...)` for both narrow and wide character format strings.

## Important APIs and data structures
The `test` lambda wraps a `std::basic_string_view<CharT>` with `std::dynamic_format` and passes it to `std::format` with a default `std::locale()`. `test_exception` verifies `std::format_error` for invalid runtime format strings. Coverage comes from `format_tests<CharT, execution_modus::partial>` and optional `format_tests_char_to_wchar_t`.

## Control flow
`main` runs the partial shared format suite for `char`, then optionally the narrow-to-wide character conversion case and the partial wide-character suite. Every shared test case is executed through the locale dynamic-format overload rather than the compile-time checked overload.

## Dependencies
The file includes `<format>`, `<locale>`, and standard/test helper headers. It requires localization support (`UNSUPPORTED: no-localization`) and C++26 dynamic format support, and uses the same shared test infrastructure as the non-locale dynamic-format driver.

## Integration points
This driver connects `std::dynamic_format`, `std::locale` overload dispatch, runtime format string parsing, and the common format behavior matrix. It complements `format.dynamic_format.pass.cpp` by confirming that adding a locale argument does not break dynamic-format-string conversion or runtime diagnostics.

## Risks
The default locale used here does not exercise locale-specific presentation differences deeply; those are handled by separate locale-specific tests. As with other runtime exception tests, exact `format_error::what()` expectations can become brittle. The partial mode intentionally skips the full buffer and exhaustive type matrix.

## Test/build signals
The file is unsupported before C++26, unsupported without localization, and expected-failing when floating-point `to_chars` is missing. Passing signals that the locale dynamic-format overload accepts runtime format strings and preserves shared formatting behavior for supported character types.
