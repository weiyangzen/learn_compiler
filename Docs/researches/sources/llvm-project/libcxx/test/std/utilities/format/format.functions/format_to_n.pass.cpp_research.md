# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to_n.pass.cpp

## Purpose
This runtime test validates the non-locale `std::format_to_n` overloads. It checks truncation behavior, returned size, returned output iterator, and behavior when the requested count is zero or negative.

## Important APIs/Data Structures
The central API is `std::format_to_n`, with `std::format_to_n_result` carrying `out` and `size`. The test compares the reported size against `std::formatted_size` and exercises `std::back_insert_iterator`, contiguous string iterators, raw character buffers, `std::list`, `std::vector`, and `std::basic_string`.

## Control Flow
A templated `test` lambda receives an expected string, a `test_format_string`, and forwarded arguments. It runs five scenarios: zero output, five-character truncation, large-count full output, direct iterator return validation, and negative count validation. `main` feeds the lambda through shared format test generators for `char`, char-to-wide conversions, and `wchar_t`.

## Dependencies
The file includes `<format>`, containers, iterators, and helper headers `format_tests.h`, `string_literal.h`, and `test_format_string.h`. The helper suite supplies broad formatting cases while this file focuses on `format_to_n` result semantics.

## Integration Points
It integrates the common formatting corpus with the `format_to_n` output API. By comparing to `std::formatted_size`, it ties `format_to_n` behavior to the size-calculation function.

## Risks
Most format-case breadth comes from external test helpers, so this file is thin by itself. The negative-count branch assumes signed pointer difference types and would not exercise equivalent behavior for unusual output iterators with unsigned difference types.

## Test/Build Signals
The test is C++20-only, disabled for a GCC always-inline issue, and expected to fail where floating-point `to_chars` is unavailable. Runtime success is expressed through `assert` checks.
