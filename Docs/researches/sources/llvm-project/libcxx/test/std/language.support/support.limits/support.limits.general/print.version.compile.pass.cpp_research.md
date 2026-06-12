# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/print.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates the feature-test macro for `<print>`. It ensures C++23 print support is advertised only when the platform and libc++ availability gates allow it.

## Important APIs and data structures
The single tested macro is `__cpp_lib_print`, expected to have value `202207L` in C++23 and later when available. This macro represents standard print facilities such as `std::print`.

## Control flow
The source includes `<print>` and `test_macros.h`. Branches before C++23 reject `__cpp_lib_print`. C++23 and C++26-or-later require the macro and value only under `!defined(_LIBCPP_VERSION) || _LIBCPP_AVAILABILITY_HAS_TO_CHARS_FLOATING_POINT`; otherwise they explicitly reject it.

## Dependencies
The file is marked `// UNSUPPORTED: no-filesystem`, reflecting print's dependency profile in this test configuration. It also depends on `<print>`, `test_macros.h`, `_LIBCPP_VERSION`, and `_LIBCPP_AVAILABILITY_HAS_TO_CHARS_FLOATING_POINT`.

## Integration points
This test integrates print feature detection with libc++ availability macros and with the related `<ostream>` support-limits test. It must align with `<version>` and platform support for floating-point formatting/conversion.

## Risks
The availability gate is the central risk. If the macro is exposed without floating-point `to_chars` support, user code may enable print paths that cannot compile or link. If it is suppressed on capable platforms, feature detection becomes overly conservative.

## Test/build signals
Lit skips the source in `no-filesystem` configurations. Otherwise, compile success confirms `__cpp_lib_print` has the expected presence and `202207L` value for the active dialect and availability condition.
