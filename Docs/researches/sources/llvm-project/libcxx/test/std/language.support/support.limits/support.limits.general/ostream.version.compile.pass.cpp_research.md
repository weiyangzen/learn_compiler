# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/ostream.version.compile.pass.cpp

## Purpose
This generated test validates feature-test macros visible through `<ostream>`. It covers `char8_t` stream support and the C++23 print macro where `<ostream>` participates in print functionality.

## Important APIs and data structures
The checked macros are `__cpp_lib_char8_t` with value `201907L` from C++20 onward and `__cpp_lib_print` with value `202207L` from C++23 onward when the implementation availability condition is satisfied.

## Control flow
The file includes `<ostream>` and `test_macros.h`, then branches by `TEST_STD_VER`. Pre-C++20 branches reject `char8_t`; pre-C++23 branches reject print. C++23 and later require `__cpp_lib_print` only when `!defined(_LIBCPP_VERSION) || _LIBCPP_AVAILABILITY_HAS_TO_CHARS_FLOATING_POINT` is true; otherwise they require it to remain undefined.

## Dependencies
The source is marked `// UNSUPPORTED: no-localization`. It depends on `<ostream>`, `test_macros.h`, `_LIBCPP_VERSION`, and `_LIBCPP_AVAILABILITY_HAS_TO_CHARS_FLOATING_POINT`.

## Integration points
This test links iostream macro reporting with both character support and print/format implementation availability. It must stay consistent with `<print>`, `<version>`, and the floating-point `to_chars` availability gates.

## Risks
`__cpp_lib_print` depends on platform availability of floating-point `to_chars` in libc++; advertising it without that support would make printing APIs appear usable when they are not. `char8_t` consistency across stream headers is another cross-header risk.

## Test/build signals
Passing compilation in localization-enabled builds confirms the correct macro behavior for the active dialect and availability gate. Mismatches are emitted as preprocessor errors.
