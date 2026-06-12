# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/limits.version.compile.pass.cpp

## Purpose
This generated test checks the feature-test macro behavior of `<limits>` for `char8_t` support. It ensures the header participates consistently in the library-wide `char8_t` feature signal.

## Important APIs and data structures
The only macro tested is `__cpp_lib_char8_t`. The expected value is `201907L` in C++20 and later. No runtime API or data structure is exercised; all checks are preprocessor-level.

## Control flow
The source includes `<limits>` and `test_macros.h`. It rejects `__cpp_lib_char8_t` in pre-C++14, C++14, and C++17 branches, then requires and value-checks the macro in C++20, C++23, and post-C++23 branches.

## Dependencies
The file depends on `<limits>`, `test_macros.h`, and the support-limits generator conventions. There are no unsupported lit annotations or libc++-specific implementation gates in this source.

## Integration points
The test fits into the broader support-limits suite and cross-header consistency for `__cpp_lib_char8_t`, which is also checked by stream, string, and string-view related headers.

## Risks
Because `char8_t` feature detection is expected to be consistent across many headers, a missing definition in `<limits>` could lead to include-order-dependent behavior. Defining it before C++20 would violate dialect isolation.

## Test/build signals
Compilation passing indicates the selected standard mode sees exactly the expected `__cpp_lib_char8_t` state from `<limits>`. Any mismatch is reported by `#error`.
