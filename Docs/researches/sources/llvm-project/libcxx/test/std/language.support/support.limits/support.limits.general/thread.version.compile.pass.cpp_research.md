# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/thread.version.compile.pass.cpp

## Purpose
This generated test validates feature-test macros provided by `<thread>`. It checks C++20 jthread support and C++23 thread formatter support in thread-enabled configurations.

## Important APIs and data structures
The macros under test are `__cpp_lib_jthread`, expected as `201911L` in C++20 and later, and `__cpp_lib_formatters`, expected as `202302L` in C++23 and later when available. These represent `std::jthread`/stop token integration and formatter specializations for thread-related types.

## Control flow
The source includes `<thread>` and `test_macros.h`, then uses the generated `TEST_STD_VER` branches. Modes before C++20 reject `jthread`; modes before C++23 reject formatters. Later branches require the relevant macros unless libc++ implementation gates suppress them.

## Dependencies
The source is marked `// UNSUPPORTED: no-threads`. It depends on `<thread>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` conditionals.

## Integration points
This file integrates thread feature detection with `<stop_token>` for `__cpp_lib_jthread`, with formatting support for `__cpp_lib_formatters`, and with `<version>`.

## Risks
Thread availability and formatter implementation readiness are the main risks. The same jthread macro must be consistently reported by both `<thread>` and `<stop_token>`.

## Test/build signals
Lit skips `no-threads`; otherwise compile success confirms the correct macro set and values. Any inconsistency appears as a compile-time `#error`.
