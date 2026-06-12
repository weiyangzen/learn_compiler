# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/stop_token.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates feature-test macro reporting from `<stop_token>`. It checks the C++20 jthread/stop-token feature signal in thread-enabled configurations.

## Important APIs and data structures
The macro under test is `__cpp_lib_jthread`, expected to have value `201911L` in C++20 and later. Although named for `jthread`, it also covers the stop token family exposed by `<stop_token>`.

## Control flow
The file includes `<stop_token>` and `test_macros.h`, then uses `TEST_STD_VER` branches. Modes before C++20 reject the macro. C++20, C++23, and C++26-or-later require `__cpp_lib_jthread == 201911L`, subject to libc++ implementation gates.

## Dependencies
The source is marked `// UNSUPPORTED: no-threads`. It depends on `<stop_token>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` conditionals.

## Integration points
This file integrates stop-token feature detection with libc++ threading support, the `<thread>` header's related macro reporting, and `<version>`.

## Risks
Because the same macro is also checked from `<thread>`, cross-header consistency is important. The macro must not be exposed in no-thread builds or before the stop-token/jthread implementation is actually available.

## Test/build signals
Lit skip behavior for `no-threads` and clean compilation otherwise are the key signals. Any macro mismatch produces a compile-time `#error`.
