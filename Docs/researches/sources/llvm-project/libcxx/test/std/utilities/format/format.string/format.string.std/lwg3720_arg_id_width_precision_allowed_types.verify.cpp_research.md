# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.string/format.string.std/lwg3720_arg_id_width_precision_allowed_types.verify.cpp

## Purpose
Compile-time diagnostic coverage for LWG3720's allowed dynamic width and precision argument types.

## Important APIs and Data Structures
Contains `test_char_width`, `test_char_precision`, and wide-character variants guarded by `TEST_HAS_NO_WIDE_CHARACTERS`. Each function calls `std::format` with invalid dynamic width or precision argument types and expected-error annotations.

## Control Flow
There is no runtime `main`; the verify test is driven by libc++'s compile-fail harness. The important path is constant evaluation of checked format strings and the resulting expected diagnostics.

## Dependencies
Depends on `<format>` and `test_macros.h`, with optional `__int128_t` cases behind `TEST_HAS_NO_INT128`.

## Integration Points
Complements the runtime `.pass.cpp` by ensuring literal `std::format` rejects invalid dynamic width/precision arguments during compile-time format checking.

## Risks
Expected diagnostic regexes can be brittle across compiler wording changes, but they intentionally pin the consteval failure mode rather than a successful runtime exception path.

## Test and Build Signals
Unsupported before C++20 and XFAILs when floating-point `to_chars` is missing. Passing means every annotated `std::format` call triggers the expected compile-time error.
