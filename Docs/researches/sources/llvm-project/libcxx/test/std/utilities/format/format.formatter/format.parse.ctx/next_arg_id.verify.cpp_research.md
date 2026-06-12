# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.parse.ctx/next_arg_id.verify.cpp

## Purpose
This negative constexpr test verifies that `next_arg_id()` is not a core constant expression when the next automatic id would be out of range.

## Important APIs/Data Structures
The tested API is `std::format_parse_context::next_arg_id()`. The context is initialized with `num_args == 0`.

## Control Flow
`test()` calls `context.next_arg_id()` on an empty argument context. `f()` wraps `static_assert(test())` with an expected compile-time error.

## Dependencies
The file includes `<format>`. It is unsupported before C++20.

## Integration Points
This is part of compile-time format string validation for automatic replacement fields.

## Risks
If out-of-range automatic numbering remains a constant expression, invalid format strings can pass consteval validation. The expected diagnostic location must track implementation behavior.

## Test/Build Signals
Success means the annotated `static_assert` fails with the expected non-constant-expression diagnostic.
