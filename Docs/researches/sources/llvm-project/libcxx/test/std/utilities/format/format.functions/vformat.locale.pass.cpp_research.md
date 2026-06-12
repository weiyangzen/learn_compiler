# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/vformat.locale.pass.cpp

## Purpose
This runtime test validates locale-taking `std::vformat` overloads. It checks both successful formatting and runtime `std::format_error` behavior for invalid runtime format strings.

## Important APIs/Data Structures
The target APIs are `std::vformat(std::locale(), fmt, std::make_format_args<context_t<CharT>>(args...))` for `char` and optional `wchar_t`. The file uses `context_t<CharT>` from the format test helpers to select the correct format context.

## Control Flow
The `test` lambda formats into a `std::basic_string` and uses `TEST_REQUIRE` to report mismatches. The `test_exception` lambda expects `std::format_error` and compares `what()` with the supplied expected text. `main` runs the full shared format corpus for `char`, char-to-wide, and `wchar_t`.

## Dependencies
The file includes `<format>`, assertions, containers, and helper headers `format_tests.h`, `string_literal.h`, `assert_macros.h`, and `concat_macros.h`. It requires localization support.

## Integration Points
This file exercises the type-erased argument path through `make_format_args` rather than checked variadic `std::format`. It also verifies that locale overloads preserve the common formatting and error behavior.

## Risks
Exception message checks can be sensitive to implementation wording. The coverage breadth comes from the external shared test driver.

## Test/Build Signals
The test is C++20-only, unsupported without localization, disabled for a GCC always-inline issue, and `XFAIL`s when floating-point `to_chars` is missing. Success requires both output equality and expected exception text.
