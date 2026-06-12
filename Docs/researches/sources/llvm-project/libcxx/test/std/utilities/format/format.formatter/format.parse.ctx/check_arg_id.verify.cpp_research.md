# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.parse.ctx/check_arg_id.verify.cpp

## Purpose
This negative constexpr test verifies that `check_arg_id(id)` with `id >= num_args` is not a core constant expression.

## Important APIs/Data Structures
The tested API is `std::format_parse_context::check_arg_id(size_t)`. The context is created with zero available arguments.

## Control Flow
`test()` constructs `std::format_parse_context context("", 0)` and calls `context.check_arg_id(1)`. `f()` attempts `static_assert(test())` with an expected compile-time error.

## Dependencies
The file includes `<format>`. It is unsupported before C++20.

## Integration Points
This protects compile-time format string checking: invalid manual argument ids must be rejected during constant evaluation.

## Risks
If runtime permissiveness leaks into constexpr mode, invalid compile-time format strings may be accepted. Diagnostic wording/location is also test-sensitive.

## Test/Build Signals
Success means the annotated `static_assert` fails with the expected non-constant-expression diagnostic.
