# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.arg/visit.pass.cpp

## Purpose
This C++26 test validates the member visitor `basic_format_arg::visit`. It checks that stored formatting arguments are exposed to visitors with the correct normalized type and value.

## Important APIs/Data Structures
The key APIs are `std::make_format_args`, `std::basic_format_args::get`, and `basic_format_arg::visit`. The test covers booleans, character types, signed and unsigned integers, floating-point values, character pointers, strings, string views with custom traits/allocators, pointers, and implementation-extension `__int128` values observed as `handle`.

## Control Flow
Generic helpers build a one-argument store, retrieve `get(0)`, and call `.visit()` with a lambda that asserts the exact visited type. `test<CharT>()` enumerates value categories and boundary values for `char` and optionally `wchar_t`.

## Dependencies
The file includes `<format>`, `<algorithm>`, `<cassert>`, `<type_traits>`, plus `constexpr_char_traits.h`, `make_string.h`, `min_allocator.h`, and `test_macros.h`. It is limited to C++26 and skips a known GCC always-inline issue.

## Integration Points
This is the member replacement for deprecated `std::visit_format_arg`. It validates the internal argument-store normalization used by the entire formatting pipeline.

## Risks
Integer promotion rules depend on `char` signedness and platform type widths. String-like inputs must preserve views without becoming dangling. Extension types stored internally must still be observed as standard `handle` values.

## Test/Build Signals
Success is runtime assertion success under C++26 and supported compiler configurations. `LIBCPP_ASSERT(format_args.__size() == 1)` also checks libc++ internal store sizing.
