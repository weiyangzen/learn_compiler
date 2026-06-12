# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.string/format.string.std/lwg3720_arg_id_width_precision_allowed_types.pass.cpp

## Purpose
Runtime coverage for LWG3720: dynamic width and precision argument IDs must be standard signed or unsigned integer types.

## Important APIs and Data Structures
Defines `test_exception` around `std::vformat` and `std::make_format_args<context_t<CharT>>`. Cases cover `bool`, character types, optional `__int128_t` and `__uint128_t`, and floating-point types as invalid width or precision arguments.

## Control Flow
`test` runs width cases with `"{:{}}"` and precision cases with `"{:0.{}}"`; each call expects `std::format_error` with the libc++ message about replacement arguments not being standard signed or unsigned integer types.

## Dependencies
Depends on `<format>`, `<cassert>`, and libc++ helpers `assert_macros.h`, `concat_macros.h`, `format.functions.common.h`, `make_string.h`, and `test_macros.h`.

## Integration Points
This test connects the standard wording in `[format.string.std]/8` to libc++'s runtime format-string parser and dynamic argument validation.

## Risks
The risk is accidentally accepting character, bool, floating-point, or non-standard integer-like types for width or precision, which would diverge from LWG3720 and make compile-time/runtime behavior inconsistent.

## Test and Build Signals
Unsupported before C++20 and marked `GCC-ALWAYS_INLINE-FIXME`; XFAILs when floating-point `to_chars` is missing. Passing requires exact `std::format_error::what()` text and both `char` and optional `wchar_t` coverage.
