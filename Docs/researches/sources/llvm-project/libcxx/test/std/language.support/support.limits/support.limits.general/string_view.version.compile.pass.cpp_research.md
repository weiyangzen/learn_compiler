# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/string_view.version.compile.pass.cpp

## Purpose
This generated support-limits test verifies feature-test macros exposed by `<string_view>`. It covers baseline string_view, constexpr string_view, char8_t, starts/ends/contains, freestanding support, and C++26 string subview work.

## Important APIs and data structures
The checked macros are `__cpp_lib_string_view`, `__cpp_lib_char8_t`, `__cpp_lib_constexpr_string_view`, `__cpp_lib_starts_ends_with`, `__cpp_lib_string_contains`, `__cpp_lib_freestanding_string_view`, and `__cpp_lib_string_subview`. Expected values include `201606L`, `201803L`, `201811L`, `201907L`, `202011L`, `202311L`, `202403L`, and `202506L`.

## Control flow
The source includes `<string_view>` and `test_macros.h`, then dispatches by `TEST_STD_VER`. Pre-C++17 branches reject string_view-related macros. Later branches require the appropriate revision values and use `_LIBCPP_VERSION` gates for features not yet implemented by libc++.

## Dependencies
Dependencies are `<string_view>`, `test_macros.h`, generated support-limits metadata, and libc++ implementation availability checks.

## Integration points
This file must align with `<string>`, `<version>`, freestanding support policy, and newer C++26 string-view related APIs. It is a key include-order consistency test for string feature detection.

## Risks
String view has multiple macro revisions, so exposing a stale `__cpp_lib_string_view` value can misrepresent available API details. Freestanding and C++26 subview support may also lag standard wording and must be gated correctly.

## Test/build signals
Compilation passing confirms `<string_view>` reports the correct macros and values for the active dialect. Failures are direct `#error` messages.
