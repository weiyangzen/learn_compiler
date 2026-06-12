# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.parse.ctx/check_arg_id.pass.cpp

## Purpose
This test validates `format_parse_context::check_arg_id(size_t)` for manual argument numbering and mixed-numbering errors.

## Important APIs/Data Structures
The key type is `std::format_parse_context`. The tested APIs are `check_arg_id`, `next_arg_id`, and thrown `std::format_error`.

## Control Flow
`test()` constructs a context with ten arguments and checks ids `0` through `9` in constant evaluation. `test_exception()` first enters automatic numbering with `next_arg_id()` and verifies a later manual `check_arg_id(0)` throws the expected message. It then checks that out-of-bounds ids are permitted at runtime for several argument counts.

## Dependencies
The file includes `<format>`, `<cassert>`, `<cstring>`, `<string_view>`, and `test_macros.h`. It is unsupported when exceptions are disabled.

## Integration Points
`check_arg_id` is used by formatter parsers for manual replacement fields. Its mode tracking coordinates with `next_arg_id` to reject mixing manual and automatic numbering.

## Risks
Runtime and constant-evaluation behavior intentionally differ for out-of-bounds ids, so implementations must branch on constant evaluation correctly. Diagnostic strings are libc++-specific under `LIBCPP_ASSERT`.

## Test/Build Signals
Success is runtime assertion success, expected `format_error` for mixed numbering, and `static_assert(test())`.
