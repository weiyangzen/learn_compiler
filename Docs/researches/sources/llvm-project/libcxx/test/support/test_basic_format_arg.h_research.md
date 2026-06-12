# Research: sources/llvm-project/libcxx/test/support/test_basic_format_arg.h

## Purpose
Provides a helper for checking the active alternative and value inside a `std::basic_format_arg`.

## Important APIs/Data Structures
The exposed function is `test_basic_format_arg<Context, T>`, which takes a `std::basic_format_arg<Context>` and an expected value.

## Control Flow
A visitor compares the visited argument type exactly against `T` and, on match, compares the value with `expected`. The helper uses `arg.visit` in C++26 and `std::visit_format_arg` before then.

## Dependencies
Includes `<concepts>`, `<format>`, `<utility>`, and `test_macros.h`.

## Integration Points
Format tests use it to validate argument storage and visitation across format contexts and standard modes.

## Risks
The visitor requires exact `decltype(a)` matching, so cv/ref or promotion differences are intentional failures. API selection changes with `TEST_STD_VER`.

## Test/Build Signals
Runtime boolean return is consumed by assertions in format tests; compile failures indicate format visitation API drift.
