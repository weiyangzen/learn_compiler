# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/vformat_to.pass.cpp

## Purpose
This runtime test validates non-locale `std::vformat_to` overloads. It focuses on correct output production, returned output iterator position, and runtime format-error propagation.

## Important APIs/Data Structures
The key API is `std::vformat_to(out, fmt, std::make_format_args<context_t<CharT>>(args...))`. The test uses `std::basic_string`, `std::list`, `std::vector`, raw arrays, and `std::back_inserter` to cover different output iterator forms.

## Control Flow
The `test` lambda writes expected output through four sink types and asserts equality or iterator distance. The `test_exception` lambda checks `std::format_error` by formatting into a temporary string. `main` runs the partial shared format test corpus for `char`, char-to-wide, and optional `wchar_t`.

## Dependencies
It includes `<format>`, containers, algorithms, and helper headers `assert_macros.h`, `concat_macros.h`, `test_macros.h`, `format_tests.h`, and `string_literal.h`.

## Integration Points
This file exercises the type-erased output-iterator formatting path, complementing both `std::format` and `std::vformat` string-returning tests.

## Risks
The fixed 4096-character buffer is sufficient only for the current shared test corpus. Runtime exception text comparisons are sensitive to implementation wording.

## Test/Build Signals
The file is C++20-only, disabled for a GCC always-inline issue, and `XFAIL`s when floating-point `to_chars` is unavailable. Assertions and `TEST_VALIDATE_EXCEPTION` provide the pass/fail signals.
