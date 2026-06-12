# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtdef/set_brackets.pass.cpp

## Purpose
This test validates `range-default-formatter<sequence>::set_brackets`. It confirms the setter is `noexcept`, constexpr-callable, and affects runtime formatting output.

## Important APIs/Data Structures
The target formatter is `std::formatter<std::vector<int>, CharT>`. The important API is `formatter.set_brackets(opening, closing)`, followed by `formatter.format(vector, format_ctx)`.

## Control Flow
`test_setter` creates a formatter, calls `set_brackets("open", "close")`, and statically checks the `noexcept` signature. During runtime evaluation, it builds a format context and asserts that formatting `{0, 42, 99}` yields `open0, 42, 99close`. `test` runs this for narrow and optional wide characters and is also used in a `static_assert`.

## Dependencies
The file includes `<format>`, `<vector>`, iterators, type traits, and helpers `make_string.h` and `test_format_context.h`.

## Integration Points
The test directly validates customization hooks on the range formatter used by sequence containers. It ensures the setter state flows into later `format` calls.

## Risks
The file notes there is no direct introspection of the formatter's stored brackets, so validation is indirect through output. Runtime formatting is skipped in constant evaluation.

## Test/Build Signals
The test is unsupported before C++23 and disabled for a GCC always-inline issue. Both runtime assertions and `static_assert(test())` must pass.
