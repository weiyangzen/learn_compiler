# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.parse.ctx/next_arg_id.pass.cpp

## Purpose
This test validates `format_parse_context::next_arg_id()` for automatic argument numbering and mixed-numbering errors.

## Important APIs/Data Structures
The key type is `std::format_parse_context`. The tested APIs are `next_arg_id`, `check_arg_id`, and thrown `std::format_error`.

## Control Flow
`test()` constructs a context with ten arguments and asserts repeated `next_arg_id()` calls return `0` through `9`. `test_exception()` first enters manual numbering with `check_arg_id(0)`, then verifies `next_arg_id()` throws the expected mixed-numbering error.

## Dependencies
It includes `<format>`, `<cassert>`, `<cstring>`, `<string_view>`, and `test_macros.h`. It is unsupported when exceptions are disabled.

## Integration Points
Automatic replacement fields use `next_arg_id()` to assign argument indices during parsing. Its mode tracking must coordinate with `check_arg_id`.

## Risks
Off-by-one errors affect all automatic replacement fields. Mixing manual and automatic numbering must be diagnosed consistently, including message checks under libc++ assertions.

## Test/Build Signals
Success is runtime assertion success, expected `format_error` for mixed numbering, and `static_assert(test())`.
